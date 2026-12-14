# Лабораторна робота 05: Керування БД, оптимізація продуктивності та автоматизація

- **Студент:** Березовий Арсеній
- **Група:** ІПЗ-31
- **Середовище:** Supabase (PostgreSQL)
- **Схема / База даних:** `bookstore_lab4` (книжковий магазин)
- **Обраний рівень складності:** Рівень 1

## 1. Аналіз продуктивності до індексації (`EXPLAIN ANALYZE`)

### 1.1. Запит 1 — JOIN, фільтр ціни та сортування
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT b.book_id, b.title, a.last_name, c.name AS category, b.price
FROM bookstore_lab4.books b
JOIN bookstore_lab4.authors a ON b.author_id = a.author_id
JOIN bookstore_lab4.categories c ON b.category_id = c.category_id
WHERE b.price >= 350
ORDER BY b.price DESC;
```
![EXPLAIN до індексів — JOIN](screenshots/01a_explain_before_join.png)

### 1.2. Запит 2 — агрегація витрат по клієнтах
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT cu.customer_id, cu.full_name,
       COUNT(o.order_id) AS orders_cnt,
       SUM(o.quantity * b.price) AS total_spent
FROM bookstore_lab4.customers cu
LEFT JOIN bookstore_lab4.orders o ON cu.customer_id = o.customer_id
LEFT JOIN bookstore_lab4.books b ON o.book_id = b.book_id
WHERE COALESCE(o.status, 'new') <> 'cancelled'
GROUP BY cu.customer_id, cu.full_name
ORDER BY total_spent DESC NULLS LAST;
```
![EXPLAIN до індексів — замовлення](screenshots/01b_explain_before_orders.png)

## 2. Створення індексів та оновлення статистики
```sql
CREATE INDEX IF NOT EXISTS idx_bookstore_books_price_desc
    ON bookstore_lab4.books (price DESC);

CREATE INDEX IF NOT EXISTS idx_bookstore_orders_customer_status
    ON bookstore_lab4.orders (customer_id, status);

CREATE INDEX IF NOT EXISTS idx_bookstore_books_pub_year
    ON bookstore_lab4.books (publication_year DESC);

ANALYZE bookstore_lab4.books;
ANALYZE bookstore_lab4.orders;
```
![Створення індексів та ANALYZE](screenshots/02_indexes_created.png)

## 3. Аналіз продуктивності після індексації

### 3.1. Запит 1 після індексів
![EXPLAIN після індексів — JOIN](screenshots/03a_explain_after_join.png)

### 3.2. Запит 2 після індексів
![EXPLAIN після індексів — замовлення](screenshots/03b_explain_after_orders.png)

## 4. Представлення (`VIEW`)
```sql
CREATE OR REPLACE VIEW bookstore_lab4.v_books_catalog AS
SELECT
    b.book_id,
    b.isbn,
    b.title,
    (a.first_name || ' ' || a.last_name) AS author_name,
    c.name AS category_name,
    b.publication_year,
    b.price,
    b.stock_qty
FROM bookstore_lab4.books b
JOIN bookstore_lab4.authors a ON b.author_id = a.author_id
JOIN bookstore_lab4.categories c ON b.category_id = c.category_id;

CREATE OR REPLACE VIEW bookstore_lab4.v_customer_spending AS
SELECT
    cu.customer_id,
    cu.full_name,
    cu.city,
    COUNT(o.order_id) AS orders_count,
    COALESCE(SUM(o.quantity * b.price) FILTER (WHERE o.status <> 'cancelled'), 0) AS total_spent
FROM bookstore_lab4.customers cu
LEFT JOIN bookstore_lab4.orders o ON cu.customer_id = o.customer_id
LEFT JOIN bookstore_lab4.books b ON o.book_id = b.book_id
GROUP BY cu.customer_id, cu.full_name, cu.city;

SELECT * FROM bookstore_lab4.v_books_catalog ORDER BY book_id LIMIT 10;
SELECT * FROM bookstore_lab4.v_customer_spending ORDER BY total_spent DESC;
```
![Вибірка з представлень](screenshots/04_views_select.png)

## 5. Тригер логування та таблиця `audit_log`
```sql
UPDATE bookstore_lab4.books SET price = price + 10 WHERE book_id = 1;
SELECT * FROM bookstore_lab4.audit_log ORDER BY log_id DESC LIMIT 5;
```
![Робота тригера та audit_log](screenshots/05_trigger_audit_log.png)

## 6. Користувач та обмеження прав доступу
У хмарному SQL Editor Supabase перемикання ролі через `SET ROLE bookstore_reader` заблоковано (`ERROR: 42501: permission denied to set role`), тому фактичні привілеї перевірено напряму через системні функції прав (`pg_roles`, `has_schema_privilege`, `has_table_privilege`)[cite: 1, 2]. Підтверджено наявність `USAGE` на схему, `SELECT` на `books` та `v_books_catalog` і відсутність `INSERT`/`UPDATE`/`DELETE` на `books`[cite: 2].

```sql
SELECT
    r.rolname,
    has_schema_privilege(r.rolname, 'bookstore_lab4', 'USAGE') AS can_use_schema,
    has_table_privilege(r.rolname, 'bookstore_lab4.books', 'SELECT') AS can_select_books,
    has_table_privilege(r.rolname, 'bookstore_lab4.books', 'INSERT') AS can_insert_books,
    has_table_privilege(r.rolname, 'bookstore_lab4.books', 'UPDATE') AS can_update_books,
    has_table_privilege(r.rolname, 'bookstore_lab4.books', 'DELETE') AS can_delete_books,
    has_table_privilege(r.rolname, 'bookstore_lab4.v_books_catalog', 'SELECT') AS can_select_view
FROM pg_roles r
WHERE r.rolname = 'bookstore_reader';
```
![Перевірка прав користувача](screenshots/06_user_permissions.png)

## 7. Висновки
Проаналізовано плани виконання запитів до і після створення трьох індексів у схемі `bookstore_lab4`, створено два представлення (`v_books_catalog`, `v_customer_spending`), реалізовано тригер аудиту змін у `audit_log` та перевірено обмеження прав доступу для `bookstore_reader`[cite: 1, 2].

## 8. Контрольні запитання

1. **Різниця між `EXPLAIN` та `EXPLAIN ANALYZE`:** `EXPLAIN` будує оціночний план без виконання запиту (`cost`, `rows`, `width`), а `EXPLAIN ANALYZE` реально виконує його й повертає фактичний час і кількість рядків (`BEGIN ... ROLLBACK` для записів). `EXPLAIN` зручний для попередньої оцінки важких запитів, `EXPLAIN ANALYZE` (з `BUFFERS`) — для замірів до/після оптимізації.
2. **Типи індексів у PostgreSQL:** B-tree (рівність, діапазони, `ORDER BY`, префіксний `LIKE`), Hash (лише `=`), GIN (масиви, `JSONB`, повнотекстовий пошук), GiST/SP-GiST (геометрія, діапазони), BRIN (великі таблиці з фізичним упорядкуванням за часом/ключем).
3. **Часткові індекси:** індексують лише рядки за умовою `WHERE`. Найбільший ефект дають за стабільного фільтра по підмножині (наприклад, активні записи або `deleted_at IS NULL`), бо менший розмір економить диск і прискорює оновлення.
4. **`VIEW` vs `MATERIALIZED VIEW`:** `VIEW` — віртуальна таблиця, перераховується при кожному зверненні (завжди актуальні дані). `MATERIALIZED VIEW` — зберігає результат фізично (швидке читання агрегатів, але потрібне оновлення через `REFRESH MATERIALIZED VIEW`).
5. **Життєвий цикл тригера та `BEFORE` / `AFTER` / `INSTEAD OF`:** складається з тригерної функції та прив'язки до події (`INSERT`/`UPDATE`/`DELETE`, `FOR EACH ROW` або `STATEMENT`). `BEFORE` працює до запису (валідація, зміна `NEW`), `AFTER` — після запису (аудит, побічні дії), `INSTEAD OF` — підміняє операцію на представленнях.
6. **Обмеження прав та рівні гранулярності:** потрібне для найменших привілеїв і захисту даних. Рівні в PostgreSQL: кластер/ролі → БД → схема → таблиця/представлення → стовпець → рядок (`RLS`) → функції/послідовності.
7. **Логічне vs фізичне резервне копіювання:** логічне (`pg_dump`/`pg_restore`) — експорт SQL/дампа, гнучке для окремих об'єктів і міграцій, але повільніше на великих БД; фізичне (`pg_basebackup`) — копія сторінок кластера, швидке для великих баз і потрібне для PITR, але жорсткіше прив'язане до версії/архітектури.
8. **Каскадні тригери:** ланцюжок спрацювань між таблицями (наприклад, зміна замовлення → перерахунок залишків → оновлення агрегатів). Несуть ризик рекурсії та прихованих побічних ефектів.
9. **Вплив індексів на `INSERT`/`UPDATE`/`DELETE`:** кожна зміна вимагає оновлення релевантних індексів, тому надмірна індексація сповільнює запис, збільшує обсяг БД і заважає HOT-оновленням.
10. **PITR (відновлення на момент часу):** відкат стану БД на потрібний момент. Потрібні базова фізична копія (`pg_basebackup`), архів WAL (`archive_mode`, `archive_command`), параметри відновлення (`restore_command`, `recovery_target_time`) і `recovery.signal`.
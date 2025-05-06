## 🗄 Схема базы данных

### 1. Изображение схемы
![4](https://github.com/user-attachments/assets/355c827c-8e3d-4951-8fba-03930d85cb3f)

### 2. SQL-файл
```sql

-- create_tables.sql
CREATE TABLE IF NOT EXISTS country (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    capital VARCHAR(100),
    language VARCHAR(50),
    population_country INTEGER,
    square_country REAL,
    currency VARCHAR(3),
    head_country VARCHAR(100),
    flag_image BLOB
);

CREATE TABLE IF NOT EXISTS region (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    capital_region VARCHAR(100),
    population_region INTEGER,
    square_region REAL,
    country_id INTEGER,
    FOREIGN KEY (country_id) REFERENCES country(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS user (
    id INTEGER PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(128) NOT NULL
);
```
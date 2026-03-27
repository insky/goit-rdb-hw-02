# Домашнє завдання до Теми 2

## 1. Перша нормальна форма (1НФ)

![p1](p1.png)

## 2. Друга нормальна форма (2НФ)

![p2_orders](p2_orders.png)
![p2_order_items](p2_order_items.png)

## 3. Третя нормальна форма (3НФ)

![p3_customers](p3_customers.png)
![p3_products](p3_products.png)
![p3_orders](p3_orders.png)
![p3_order_items](p3_order_items.png)

## 4. ER-діаграма

![p4](p4.png)

## 5. Tаблиці в базі даних

![p5](p5.png)


## DDL-скрипт для створення таблиць

```sql
CREATE TABLE Customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL
) ENGINE=InnoDB;


CREATE TABLE Products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
) ENGINE=InnoDB;


CREATE TABLE Orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES Customers(id)
) ENGINE=InnoDB;


CREATE TABLE OrderItems (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(id),
    FOREIGN KEY (product_id) REFERENCES Products(id),
    UNIQUE KEY (order_id, product_id)
) ENGINE=InnoDB;

```

# 1. Завдання

Напишіть SQL запит, який буде відображати таблицю order_details та поле customer_id з таблиці orders відповідно для
кожного поля запису з таблиці order_details.

Це має бути зроблено за допомогою вкладеного запиту в операторі SELECT.

## Рішення

```mysql
SELECT od.*,
       (SELECT customer_id
        FROM orders AS o
        WHERE o.id = od.order_id) AS customer_id
FROM order_details AS od;
```

![1](p1.png)

# 2. Завдання

Напишіть SQL запит, який буде відображати таблицю order_details. Відфільтруйте результати так, щоб відповідний запис із
таблиці orders виконував умову shipper_id=3.

Це має бути зроблено за допомогою вкладеного запиту в операторі WHERE.

## Рішення

```mysql
SELECT od.*
FROM order_details AS od
WHERE od.order_id IN (SELECT id
                      FROM orders AS o
                      WHERE o.shipper_id = 3);
```

![2](p2.png)

# 3. Завдання

Напишіть SQL запит, вкладений в операторі FROM, який буде обирати рядки з умовою quantity>10 з таблиці order_details.
Для отриманих даних знайдіть середнє значення поля quantity — групувати слід за order_id.

## Рішення

```mysql
SELECT filtered_od.order_id, AVG(filtered_od.quantity) AS avg_quantity
FROM (SELECT *
      FROM order_details AS od
      WHERE od.quantity > 10) AS filtered_od
GROUP BY filtered_od.order_id;
```

![3](p3.png)

# 4. Завдання

Розв’яжіть завдання 3, використовуючи оператор WITH для створення тимчасової таблиці temp. Якщо ваша версія MySQL більш
рання, ніж 8.0, створіть цей запит за аналогією до того, як це зроблено в конспекті.

## Рішення

```mysql
WITH temp AS (SELECT order_id, quantity
              FROM order_details
              WHERE quantity > 10)
SELECT order_id, AVG(quantity) AS avg_quantity
FROM temp
GROUP BY order_id;
```

![4](p4.png)

# 5. Завдання

Створіть функцію з двома параметрами, яка буде ділити перший параметр на другий. Обидва параметри та значення, що
повертається, повинні мати тип FLOAT.

Використайте конструкцію DROP FUNCTION IF EXISTS. Застосуйте функцію до атрибута quantity таблиці order_details . Другим
параметром може бути довільне число на ваш розсуд.

## Рішення

```mysql
DROP FUNCTION IF EXISTS func_div;

DELIMITER //

CREATE FUNCTION func_div(a FLOAT, b FLOAT)
    RETURNS FLOAT
    DETERMINISTIC
    NO SQL
BEGIN
    DECLARE result FLOAT;
    SET result = a / b;
    RETURN result;
END //

DELIMITER ;
```

```mysql
SELECT *, func_div(quantity, 2) AS quantity_divided
FROM order_details;
```

![5](p5.png)
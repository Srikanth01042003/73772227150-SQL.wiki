SELECT * FROM products WHERE price > 20;

![image](https://github.com/user-attachments/assets/8f1ace85-6338-4c0c-9dcc-aa2f215b396e)


SELECT * FROM products WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Electronics') AND quantity > 20;

![image](https://github.com/user-attachments/assets/591d679b-5213-40ab-919c-3aad46a53544)

SELECT * FROM products WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Stationary') OR price < 5;

![image](https://github.com/user-attachments/assets/1cfb059f-42a0-4b63-abb3-e24e6321563e)


SELECT * FROM products WHERE category_id IN ( SELECT category_id FROM categories WHERE category_name IN ('Stationary', 'Furniture') );

![image](https://github.com/user-attachments/assets/475d1738-0626-48d0-93b0-8bdf6993f796)

SELECT * FROM products WHERE category_id NOT IN ( SELECT category_id FROM categories WHERE category_name = 'Electronics' );

![image](https://github.com/user-attachments/assets/815ba5b3-0e52-47d2-8ee3-3edac808440a)

SELECT * FROM products WHERE product_name LIKE '%Pen%';

![image](https://github.com/user-attachments/assets/830df065-4a63-444a-9dce-b61d4fb112f8)

UPDATE products SET price = 90 WHERE product_name = 'Chair';

![image](https://github.com/user-attachments/assets/89ca3a7b-b7c3-44df-b7d5-b98ce6a87eb4)




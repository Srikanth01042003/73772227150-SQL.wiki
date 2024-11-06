SELECT product_name FROM products WHERE price > ALL ( SELECT price FROM products WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Stationary') );

![image](https://github.com/user-attachments/assets/73bb346d-def3-45f3-ae10-be4efa945c4a)

CREATE TABLE categories ( category_id INT AUTO_INCREMENT PRIMARY KEY, category_name VARCHAR(100) NOT NULL );

CREATE TABLE products ( product_id INT AUTO_INCREMENT PRIMARY KEY, product_name VARCHAR(100) NOT NULL, price DECIMAL(10, 2) NOT NULL, quantity INT NOT NULL, category_id INT, FOREIGN KEY (category_id) REFERENCES categories(category_id) ); INSERT INTO categories (category_name) VALUES ('Stationary'), ('Electronics'), ('Furniture');

INSERT INTO products (product_name, price, quantity, category_id) VALUES ('Pen', 1.50, 100, 1), ('Pencil', 0.75, 150, 1), ('Notebook', 2.50, 200, 1), ('Headphones', 50.00, 30, 2), ('Charger', 20.00, 25, 2), ('Desk', 150.00, 10, 3), ('Chair', 85.00, 15, 3); select * from categories; select * from products;



![image](https://github.com/user-attachments/assets/2d4575f2-f7fb-4fd1-afba-dcd3ab63df9f)

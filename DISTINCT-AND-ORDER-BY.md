CREATE TABLE products ( product_id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100) NOT NULL, price DECIMAL(10, 2) NOT NULL, quantity INT NOT NULL);

insert into products(name,price, quantity) values ("Pen",50,100),("Pencil",10,150),("Marker",25,75),("Headphones",750,30),("Charger",1500,25),("Battery",1500,20); select * from products;

ALTER TABLE products ADD category VARCHAR(100) default null; UPDATE products SET category = 'Stationary' WHERE name IN ('Pen', 'Pencil', 'Marker'); UPDATE products SET category = 'Electronics' WHERE name IN ('Headphones', 'Charger', 'Battery'); select * from products;     
  
![image](https://github.com/user-attachments/assets/2fca96fe-01fe-490f-8c01-842fc15936e2)


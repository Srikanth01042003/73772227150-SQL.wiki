CREATE TABLE orders ( order_id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, order_date DATE NOT NULL, total_amount DECIMAL(10, 2) NOT NULL);

insert into orders(customer_id, order_date,total_amount) values (101,"2024-10-30",500),(102,"2024-10-30",390),(103,"2024-10-31",230); select * from orders;

![image](https://github.com/user-attachments/assets/25450336-68b1-4f6c-9581-b3f268fe6950)

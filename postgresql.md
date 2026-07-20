1. Display all books with their titles and prices, ordered by price (lowest to highest)
   -- select title, price from books order by price asc

2. Find all distinct countries where customers are from
   --select distinct country from customers;

3. Find all books whose titles start with "The"
   --select \* from books
   --where title like 'The%';

4. Change the column name first_name to customer_first_name in the customers table
   --alter table customers
   --rename column first_name to customers_first_name;

5. Find all books in the Fantasy genre
   --select \* from books where genre = 'Fantasy';

6. Count the total number of orders in the database
   --select count (\*) from orders;

7. Find the average price of books by genre, but only show genres with an average price greater than $14
   --select genre, avg(price) from books
   --group by genre
   --having avg(price) > 14

8. Find all customers whose email addresses end with .com and are from either USA or UK
   --select \* from customers
   --where email like '%.com'
   --and country in ('USA', 'UK');

9. Display all customers with their full name in uppercase (concatenated first and last name),original email, and city in lowercase. Only show customers from USA or UK
   --select
   --upper(customers_first_name || ' ' || last_name ) as full_name,
   --email,
   --lower(city) as city
   --from customers where country in ('USA', 'UK');

10. Find the total revenue, average order amount, maximum order amount, and minimum order amount from all orders placed in June 2023.
    --select
    --sum(total_amount)as toatal_revenue,
    --avg(total_amount)as avg_order_amount,
    --max(total_amount)as max_order_amount,
    --min(total_amount)as min_order_amount
    --from orders
    --where order_date >='2023-06-01' AND order_date < '2023-07-01';

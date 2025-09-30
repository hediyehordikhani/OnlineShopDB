# OnlineShopDB
This is a sample **SQL Server 2019 project** for an **Online Shop Database**.   It demonstrates database design, SQL queries, and reporting for both **learning** and **portfolio 
# 🛍️ Online Shop Database (SQL Server 2019) | دیتابیس فروشگاه آنلاین

این یک پروژه نمونه با **SQL Server 2019** هست که برای تمرین و نمایش مهارت‌های دیتابیس طراحی شده.  
هدف این پروژه طراحی دیتابیس یک فروشگاه آنلاین، نوشتن کوئری‌های مختلف، و تولید گزارش‌های تحلیلی است.  


---

 Project Structure | ساختار پروژه
- `OnlineShopDB.sql` → اسکریپت ایجاد دیتابیس و جداول + داده نمونه  
- `Reports.sql` → کوئری‌ها و گزارش‌های تحلیلی  
- `ERD.png` → دیاگرام موجودیت-ارتباط (ERD)  

---

 Database Schema | طرح پایگاه داده
پایگاه داده شامل ۵ جدول اصلی است:  

1. **Customers | مشتری‌ها**  
   - CustomerID, FirstName, LastName, Email, Phone, CreatedAt  

2. **Products | محصولات**  
   - ProductID, ProductName, Category, Price, Stock, CreatedAt  

3. **Orders | سفارش‌ها**  
   - OrderID, CustomerID (FK), OrderDate, Status  

4. **OrderItems | آیتم‌های سفارش**  
   - OrderItemID, OrderID (FK), ProductID (FK), Quantity, Price  

5. **Payments | پرداخت‌ها**  
   - PaymentID, OrderID (FK), Amount, PaymentDate, Method  

---

 ERD (Entity Relationship Diagram)
![ERD](ERD.png)

---

 Sample Queries | نمونه کوئری‌ها

 1. Orders with Customer Name | سفارش‌ها به همراه نام مشتری

SELECT o.OrderID, c.FirstName + ' ' + c.LastName AS CustomerName, 
       o.OrderDate, o.Status
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID;
-----------------------
2.Total Sales by Product | مجموع فروش هر محصول

SELECT p.ProductName, SUM(oi.Quantity * oi.Price) AS TotalSales     
FROM OrderItems oi
JOIN Products p ON oi.ProductID = p.ProductID
GROUP BY p.ProductName
ORDER BY TotalSales DESC;

-----------------------
3. Top Customers | مشتریان برتر بر اساس خرید

SELECT c.FirstName, c.LastName, SUM(p.Amount) AS TotalSpent
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN Payments p ON o.OrderID = p.OrderID
GROUP BY c.FirstName, c.LastName
ORDER BY TotalSpent DESC;

4. Monthly Sales Report | گزارش فروش ماهانه

CREATE VIEW MonthlySalesReport AS
SELECT 
    YEAR(OrderDate) AS Year,
    MONTH(OrderDate) AS Month,
    SUM(oi.Quantity * oi.Price) AS TotalSales
FROM Orders o
JOIN OrderItems oi ON o.OrderID = oi.OrderID
GROUP BY YEAR(OrderDate), MONTH(OrderDate);

How to Use | نحوه استفاده

اجرای فایل OnlineShopDB.sql در SQL Server Management Studio (SSMS)

وارد کردن داده نمونه در جداول

اجرای Reports.sql برای تست کوئری‌ها

توسعه یا تغییر کوئری‌ها بر اساس نیاز
Skills Demonstrated | مهارت‌های نشان‌داده‌شده

Database Design (طراحی دیتابیس و Normalization)

SQL Queries (JOIN, GROUP BY, Subqueries, CTEs, Window Functions)

Reporting (Views & Stored Procedures)

ERD Documentation (مستندسازی دیتابیس)


Author | نویسنده
👤 [Zeinab.Ordikhani]
📧 zeinab.ordikhanii@gmail.com



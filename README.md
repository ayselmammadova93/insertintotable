# insertintotable
[insert.sql](https://github.com/user-attachments/files/22036844/insert.sql)
INSERT INTO Categories (category_id, name) VALUES (1, 'Smartphones');
INSERT INTO Categories (category_id, name) VALUES (2, 'Laptops');
INSERT INTO Categories (category_id, name) VALUES (3, 'Tablets');
INSERT INTO Categories (category_id, name) VALUES (4, 'Accessories');
INSERT INTO Categories (category_id, name) VALUES (5, 'Wearables');
 select * from Categories ;
 
INSERT INTO Stores (store_id, name, city, address, phone) VALUES (1, 'SmartCore Baku Central', 'Baku', 'Nizami St. 100','0506008181');
INSERT INTO Stores (store_id, name, city, address, phone) VALUES (2, 'SmartCore Ganja', 'Ganca', 'Xan Sarayi Square','0506018181');
INSERT INTO Stores (store_id, name, city, address, phone) VALUES (3, 'SmartCore Sumqayit', 'Sumqayit', 'Sumqayit Blvd. 45','0516018182');
INSERT INTO Stores (store_id, name, city, address, phone) VALUES (4, 'SmartCore Mingachevir', 'Mingachevir', 'Azadliq Ave. 10','0106028182');
INSERT INTO Stores (store_id, name, city, address, phone) VALUES (5, 'SmartCore Lankaran', 'Lankaran', 'Heydar Aliyev St. 5','0506018001');
select * from Stores;

INSERT INTO Products VALUES (1, 'iPhone 15 Pro', 1, 'Apple', 1199.99, 50);
INSERT INTO Products VALUES (2, 'Samsung Galaxy S24 Ultra', 1, 'Samsung', 1099.99, 60);
INSERT INTO Products VALUES (3, 'Google Pixel 8 Pro', 1, 'Google', 899.99, 40);
INSERT INTO Products VALUES (4, 'Xiaomi 14 Pro', 1, 'Xiaomi', 799.99, 55);
INSERT INTO Products VALUES (5, 'OnePlus 12', 1, 'OnePlus', 749.99, 35);
INSERT INTO Products VALUES (6, 'Huawei P60 Pro', 1, 'Huawei', 899.00, 30);
INSERT INTO Products VALUES (7, 'Oppo Find X7', 1, 'Oppo', 849.00, 45);
INSERT INTO Products VALUES (8, 'Vivo X100', 1, 'Vivo', 799.00, 33);
INSERT INTO Products VALUES (9, 'Realme GT5', 1, 'Realme', 699.00, 38);
INSERT INTO Products VALUES (10, 'Sony Xperia 1 V', 1, 'Sony', 999.00, 20);
INSERT INTO Products VALUES (11, 'MacBook Air M3', 2, 'Apple', 1299.99, 25);
INSERT INTO Products VALUES (12, 'Dell XPS 13', 2, 'Dell', 1099.00, 30);
INSERT INTO Products VALUES (13, 'HP Spectre x360', 2, 'HP', 1149.00, 28);
INSERT INTO Products VALUES (14, 'Lenovo ThinkPad X1 Carbon', 2, 'Lenovo', 1299.00, 32);
INSERT INTO Products VALUES (15, 'ASUS ZenBook 14', 2, 'ASUS', 999.99, 50);
INSERT INTO Products VALUES (16, 'Microsoft Surface Laptop 6', 2, 'Microsoft', 1199.00, 27);
INSERT INTO Products VALUES (17, 'Acer Swift X', 2, 'Acer', 849.00, 45);
INSERT INTO Products VALUES (18, 'MSI Prestige 14', 2, 'MSI', 999.00, 38);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (19, 'MSI Prestige 14', 2, 'MSI', 1439.99, 85);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (20, 'Huawei MateBook X Pro', 2, 'Huawei', 1169.99, 60);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (21, 'Razer Blade 14', 2, 'Razer', 2229.99, 72);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (22, 'iPad Pro 12.9', 3, 'Apple', 2119.99, 35);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (23, 'Samsung Galaxy Tab S9 Ultra', 3, 'Samsung', 1059.99, 42);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (24, 'Microsoft Surface Pro9', 3, 'Microsoft', 1342.99, 21);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (25, 'Lenovo Tab P12 Pro', 3, 'Lenovo', 1569.99, 60);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (26, 'Xiaomi Pad6', 3, 'Xiaomi', 879.99, 45);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (27, 'Amazon Fire Max 11', 3, 'Amazon', 2319.99, 50);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (28, 'Realme Pad X', 3, 'Realme', 1169.99, 25);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (29, 'Nokia T21', 3, 'Nokia', 599.99, 15);
INSERT INTO Products (product_id, name, category_id, brand, price, stock_quantity)
VALUES (30, 'TCL Tab Pro 5G', 3, 'TCL', 1029.99, 35);
INSERT INTO Products VALUES (31, 'Apple Watch Series 9', 4, 'Apple', 449.00, 50);
INSERT INTO Products VALUES (32, 'Samsung Galaxy Watch 6', 4, 'Samsung', 399.00, 60);
INSERT INTO Products VALUES (33, 'Huawei Watch GT 4', 4, 'Huawei', 349.00, 30);
INSERT INTO Products VALUES (34, 'Fitbit Sense 2', 4, 'Fitbit', 299.00, 45);
INSERT INTO Products VALUES (35, 'Garmin Forerunner 965', 4, 'Garmin', 499.00, 25);
INSERT INTO Products VALUES (36, 'Xiaomi Smart Band 8', 4, 'Xiaomi', 59.00, 80);
INSERT INTO Products VALUES (37, 'Amazfit GTR 4', 4, 'Amazfit', 199.00, 35);
INSERT INTO Products VALUES (38, 'Realme Watch 3 Pro', 4, 'Realme', 129.00, 40);
INSERT INTO Products VALUES (39, 'Fossil Gen 6', 4, 'Fossil', 249.00, 28);
INSERT INTO Products VALUES (40, 'Mobvoi TicWatch Pro 5', 4, 'Mobvoi', 349.00, 22);
INSERT INTO Products VALUES (41, 'Apple AirPods Pro (2nd Gen)', 5, 'Apple', 249.00, 60);
INSERT INTO Products VALUES (42, 'Samsung Galaxy Buds 2 Pro', 5, 'Samsung', 229.00, 55);
INSERT INTO Products VALUES (43, 'Logitech MX Master 3S Mouse', 5, 'Logitech', 99.00, 45);
INSERT INTO Products VALUES (44, 'Razer BlackWidow V4 Keyboard', 5, 'Razer', 179.00, 30);
INSERT INTO Products VALUES (45, 'Anker Soundcore Life Q35', 5, 'Anker', 129.00, 40);
INSERT INTO Products VALUES (46, 'JBL Flip 6 Speaker', 5, 'JBL', 119.00, 48);
INSERT INTO Products VALUES (47, 'Baseus GaN3 Fast Charger', 5, 'Baseus', 39.00, 70);
INSERT INTO Products VALUES (48, 'Sandisk Extreme SSD 1TB', 5, 'Sandisk', 139.00, 34);
INSERT INTO Products VALUES (49, 'TP-Link Archer AX73 Router', 5, 'TP-Link', 159.00, 25);
INSERT INTO Products VALUES (50, 'ASUS ROG Strix XG27AQ Monitor', 5, 'ASUS', 399.00, 20);

select * from products order by product_id;

INSERT INTO Employees (employee_id, first_name, last_name, email, phone, store_id, hire_date,status)
VALUES (1, 'Rəşad', 'Əliyev', 'rashad.aliyev@smartcore.az', '0509874564', 1, TO_DATE('2023-01-15', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (2, 'Nigar', 'İsmayılova', 'nigar.ismayilova@smartcore.az', '0552378566', 1, TO_DATE('2023-03-10', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees  VALUES (3, 'Orxan', 'Hüseynov', 'orxan.huseynov@smartcore.az', '0513456745', 2, TO_DATE('2022-11-01', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (4, 'Günay', 'Quliyeva', 'gunay.quliyeva@smartcore.az', '0504391229', 2, TO_DATE('2023-06-21', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (5, 'Emin', 'Məmmədli', 'emin.mammadli@smartcore.az', '0702385608', 3, TO_DATE('2022-09-05', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (6, 'Aytac', 'Əsədova', 'aytac.esedova@smartcore.az', '0105421202', 3, TO_DATE('2023-02-12', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (7, 'Kamal', 'Nəcəfov', 'kamal.necefov@smartcore.az', '0558769996', 4, TO_DATE('2023-04-01', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (8, 'Ləman', 'Zeynalova', 'leman.zeynalova@smartcore.az', '0773126578', 4, TO_DATE('2022-12-18', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (9, 'Murad', 'Rzayev', 'murad.rzayev@smartcore.az', '0503405872', 5, TO_DATE('2023-05-08', 'YYYY-MM-DD'), 'ACTIVE');

INSERT INTO Employees VALUES (10, 'Zəhra', 'Səfərova', 'zehra.safarova@smartcore.az', '0557994424', 5, TO_DATE('2023-07-25', 'YYYY-MM-DD'), 'ACTIVE');

select * from Employees;

set serverout on;
BEGIN
  FOR i IN 1..100 LOOP
    INSERT INTO Customers (
      customer_id,
      first_name,
      last_name,
      email,
      phone,
      created_at
    ) VALUES (
      i,
      'Musteri_' || i, -- first_name
      'Soyad_' || i,    -- last_name
      'customer' || i || '@example.az', -- email (UNIQUE)
      '+99450' || TO_CHAR(DBMS_RANDOM.VALUE(1000000, 9999999), '9999999'), -- phone
      SYSDATE - TRUNC(DBMS_RANDOM.VALUE(0, 365)) -- random created_at from last 1 year
    );
  END LOOP;
  COMMIT;
END;
/
select * from Customers;

DECLARE
  v_order_id     NUMBER := 1000;
  v_statuses     SYS.ODCIVARCHAR2LIST := SYS.ODCIVARCHAR2LIST('Cancelled', 'Pending', 'Completed', 'Processing');
  v_product_id   NUMBER;
  v_price        NUMBER;
BEGIN
  FOR i IN 1..200 LOOP
    -- Yeni sifariş ID-si
    v_order_id := v_order_id + 1;

    -- Orders cədvəlinə insert
    INSERT INTO Orderss (
      order_id,
      customer_id,
      employee_id,
      order_date,
      status,
      store_id
    ) VALUES (
      v_order_id,
      TRUNC(DBMS_RANDOM.VALUE(1, 100)),   -- Random müştəri ID
      TRUNC(DBMS_RANDOM.VALUE(1, 10)),    -- Random işçi ID
      SYSDATE - TRUNC(DBMS_RANDOM.VALUE(1, 365)), 
      v_statuses(TRUNC(DBMS_RANDOM.VALUE(1, 5))), -- Random status
      TRUNC(DBMS_RANDOM.VALUE(1, 6))      -- 1-5 arası mağaza
    );

    -- 1-dən 3-ə qədər məhsul əlavə et OrderItems cədvəlinə
    FOR j IN 1..TRUNC(DBMS_RANDOM.VALUE(1, 3)) 
    LOOP
      v_product_id := TRUNC(DBMS_RANDOM.VALUE(1, 51)); -- 1-50 arası məhsullar
      SELECT price INTO v_price FROM Products WHERE product_id = v_product_id;

      INSERT INTO OrderItems (
        order_id,
        product_id,
        quantity,
        unit_price
      ) VALUES (
        v_order_id,
        v_product_id,
        TRUNC(DBMS_RANDOM.VALUE(1, 5)), -- 1-4 ədəd məhsul
        v_price
      );
    END LOOP;

  END LOOP;
  COMMIT;
END;
/

select * from orderss;
select * from orderitems;

DECLARE
  v_payment_id   NUMBER := 3000;
  v_amount       NUMBER(10,2);
  v_date         DATE;
  v_methods      SYS.ODCIVARCHAR2LIST := SYS.ODCIVARCHAR2LIST('Cash','Card','Online','Credit','Other');
  v_statuses     SYS.ODCIVARCHAR2LIST := SYS.ODCIVARCHAR2LIST('PENDING','COMPLETED','FAILED');
  cursor cur_orderid is (Select order_id from orderss);
BEGIN
  FOR r IN cur_orderid LOOP
    -- Məbləği hesabla: həmin sifarişə uyğun OrderItems qiymətlərinin cəmi
    SELECT SUM(quantity * unit_price)
    INTO v_amount
    FROM OrderItems
    WHERE order_id = r.order_id;
    
    select order_date into v_date from Orderss where order_id = r.order_id;

    v_payment_id := v_payment_id + 1;

    INSERT INTO Payments (
      payment_id,
      order_id,
      amount,
      payment_date,
      method,
      status
    ) VALUES (
      v_payment_id,
      r.order_id,
      v_amount,
      v_date,
      v_methods(TRUNC(DBMS_RANDOM.VALUE(1, 6))), -- Random method
      v_statuses(TRUNC(DBMS_RANDOM.VALUE(1, 4))) -- Random status
    );
  END LOOP;
  COMMIT;
END;
/
select * from Payments;
select * from v$version;

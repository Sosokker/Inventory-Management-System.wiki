## Query Examples

We are using Django ORM with PostgreSQL so here are our examples of queries according to business activities.

---

### Inventory Management
> Efficient tracking of stock levels, reordering processes, and preventing stockouts require real-time data on inventory are crucial for streamlined operations

1. List all items with some number of stock
```SQL
SELECT * FROM Item WHERE quantity < <some number>;
```

2. Update current stock after a new supply arrives
```SQL
UPDATE Inventory SET current_stock = current_stock + <quantity_received> WHERE inventory_id = <inventory_id>;
```

3. Retrieve the total value of the current inventory
```SQL
SELECT * FROM Item WHERE quantity < 100;
```

4. Display items with their respective inventory details
```SQL
SELECT * FROM Item WHERE quantity < 100;
```

---

### Order Processing
> From order placement to fulfillment, data on product availability, location in the warehouse, and shipping details is essential for timely and accurate order processing

5. List items available for ordering (quantity > 0)
```SQL
SELECT * FROM Item WHERE quantity > 0;
```

6. Retrieve order details with product availability:
```SQL
SELECT o.*, i.quantity AS available_quantity
FROM Order o
INNER JOIN Item i ON o.item_id = i.item_id;
```

7. Update order status after fulfillment
```SQL
UPDATE Order SET status = 'Fulfilled' WHERE order_id = <order_id>;
```

8. Display order details with shipping information
```SQL
SELECT o.*, s.shipping_details
FROM Order o
INNER JOIN Shipping s ON o.order_id = s.order_id;
```

---

### Shipping and Logistics
> Tracking shipments, optimizing routes, and ensuring timely delivery rely on data related to order status, warehouse location, and logistics information

9. Track shipments for a specific order
```SQL
SELECT s.*
FROM Shipping s
INNER JOIN Order o ON s.order_id = o.order_id
WHERE o.order_id = <order_id>;

```

10. Optimize route by considering warehouse locations
```SQL
SELECT w.name, w.address
FROM Warehouse w
ORDER BY (SELECT COUNT(*) FROM Order WHERE destination_warehouse_id = w.warehouse_id) DESC;

```

11. Ensure timely delivery by identifying delayed shipments
```SQL
SELECT o.*, s.shipping_status
FROM Order o
INNER JOIN Shipping s ON o.order_id = s.order_id
WHERE s.expected_delivery_date < CURRENT_DATE AND s.shipping_status != 'Delivered';
```

---

### Business Intelligence
> Operational improvements relies on collecting and processing various data sets

12. Analyze monthly order trends
```SQL
SELECT EXTRACT(MONTH FROM order_date) AS month, COUNT(*) AS order_count
FROM Order
GROUP BY month
ORDER BY month;
```

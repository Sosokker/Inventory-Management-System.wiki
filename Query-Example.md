## Query Examples

We are using Django ORM with PostgreSQL so here are our examples of queries according to business activities.

We will provide both Django (Python) query and SQL syntax query.

---

**`NOTE:`** In Django, when we migrate the model, Django will auto create table name `myappname_modelname` for example:

App name is `inventory`
```python
class Warehouse(models.Model):
    # ... fields for Warehouse ...

class Inventory(models.Model):
    warehouse = models.ForeignKey(Warehouse, on_delete=models.CASCADE)
```

Tables in database will be

```
inventory_warehouse
inventory_inventory
```

so you will see that every SQL query is inventory_<modelname> because we assume that our app name is `inventory` 

---

### Inventory Management
> Efficient tracking of stock levels, reordering processes, and preventing stockouts require real-time data on inventory are crucial for streamlined operations

1. Retrieve all items in a specific warehouse with their current stock percentage
```SQL
SELECT * 
FROM inventory_item
INNER JOIN inventory_inventory ON inventory_item.inventory_id = inventory_inventory.id
INNER JOIN inventory_warehouse ON inventory_inventory.warehouse_id = inventory_warehouse.id
WHERE inventory_warehouse.name = 'WarehouseName';

```
```python
items_in_warehouse = Item.objects.filter(inventory__warehouse__name='WarehouseName')
```

2.  Find items with specific stock numbers in any warehouse
```SQL
SELECT * 
FROM inventory_item
INNER JOIN inventory_inventory ON inventory_item.inventory_id = inventory_inventory.id
WHERE inventory_item.quantity < inventory_inventory.min_stock;

```
```python
low_stock_items = Item.objects.filter(quantity__lt=F('inventory__min_stock'))
```

3. Retrieve all warehouses with freezer facilities
```SQL
SELECT * 
FROM inventory_warehouse 
WHERE inventory_warehouse.have_freeze = TRUE;
```
```python
warehouses_with_freezer = Warehouse.objects.filter(have_freeze=True)
```

---

### Order Processing
> From order placement to fulfillment, data on product availability, location in the warehouse, and shipping details is essential for timely and accurate order processing

4. Retrieve all orders with customer information and ordered item details
```SQL
SELECT * 
FROM inventory_order
INNER JOIN inventory_customer ON inventory_order.customer_id = inventory_customer.id
INNER JOIN inventory_item ON inventory_order.item_id = inventory_item.id;
```
```python
orders_info = Order.objects.select_related('customer', 'item')
```

5. Find orders placed in the last 7 days
```SQL
SELECT * 
FROM inventory_order 
WHERE inventory_order.order_date >= NOW() - INTERVAL '7 days';
```
```python
recent_orders = Order.objects.filter(order_date__gte=timezone.now() - timedelta(days=7))
```

6.  Retrieve total quantity of items ordered by a specific customer
```SQL
SELECT SUM(inventory_order.quantity) AS total_quantity
FROM inventory_order
INNER JOIN inventory_customer ON inventory_order.customer_id = inventory_customer.id
WHERE inventory_customer.name = 'CustomerName';
```
```python
total_quantity_ordered = Order.objects.filter(customer__name='CustomerName').aggregate(total_quantity=Sum('quantity'))
```

---

### Shipping and Logistics
> Tracking shipments, optimizing routes, and ensuring timely delivery rely on data related to order status, warehouse location, and logistics information

7. Retrieve all transfers with warehouse details and transferred item information
```SQL
SELECT * 
FROM inventory_transfer
INNER JOIN inventory_warehouse AS from_warehouse ON inventory_transfer.from_warehouse_id = from_warehouse.id
INNER JOIN inventory_warehouse AS to_warehouse ON inventory_transfer.to_warehouse_id = to_warehouse.id
INNER JOIN inventory_item ON inventory_transfer.item_id = inventory_item.id;
```
```python
transfer_info = Transfer.objects.select_related('from_warehouse', 'to_warehouse', 'item')
```

8. Find all transfers initiated in the last 14 days
```SQL
SELECT * 
FROM inventory_transfer 
WHERE inventory_transfer.from_date_timestamp >= NOW() - INTERVAL '14 days';
```
```python
recent_transfers = Transfer.objects.filter(from_date_timestamp__gte=timezone.now() - timedelta(days=14))
```

9. Retrieve the quantity of a specific item transferred between two warehouses
```SQL
SELECT SUM(inventory_transfer.quantity) AS total_quantity
FROM inventory_transfer
INNER JOIN inventory_warehouse AS from_warehouse ON inventory_transfer.from_warehouse_id = from_warehouse.id
INNER JOIN inventory_warehouse AS to_warehouse ON inventory_transfer.to_warehouse_id = to_warehouse.id
INNER JOIN inventory_item ON inventory_transfer.item_id = inventory_item.id
WHERE inventory_item.name = 'ItemName' AND from_warehouse.name = 'FromWarehouse' AND to_warehouse.name = 'ToWarehouse';
```
```python
transfer_quantity = Transfer.objects.filter(item__name='ItemName', from_warehouse__name='FromWarehouse', to_warehouse__name='ToWarehouse').aggregate(total_quantity=Sum('quantity'))
```

### Business Intelligence
> Operational improvements relies on collecting and processing various data sets

10. Retrieve the average weight of items in each category
```SQL
SELECT inventory_item.category, AVG(inventory_item.weight) AS avg_weight
FROM inventory_item
GROUP BY inventory_item.category;
```
```python
avg_weight_by_category = Item.objects.values('category').annotate(avg_weight=Avg('weight'))
```

11. Find the top 5 items with the highest current stock percentage
```SQL
SELECT * 
FROM inventory_item
INNER JOIN inventory_inventory ON inventory_item.inventory_id = inventory_inventory.id
ORDER BY inventory_inventory.current_stock / inventory_inventory.max_stock DESC
LIMIT 5;
```
```python
top_stock_items = Item.objects.order_by('-inventory__stock_percentage')[:5]
```

12. Retrieve the count of items in each warehouse
```SQL
SELECT inventory_warehouse.name, COUNT(inventory_item.id) AS item_count
FROM inventory_item
INNER JOIN inventory_inventory ON inventory_item.inventory_id = inventory_inventory.id
INNER JOIN inventory_warehouse ON inventory_inventory.warehouse_id = inventory_warehouse.id
GROUP BY inventory_warehouse.name;
```
```python
items_count_by_warehouse = Item.objects.values('inventory__warehouse__name').annotate(item_count=Count('id'))
```
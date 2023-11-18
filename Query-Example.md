## Query Examples

We are using Django ORM with PostgreSQL so here are our examples of queries according to business activities.

We will provide both Django (Python) query and SQL syntax query.

---

### Inventory Management
> Efficient tracking of stock levels, reordering processes, and preventing stockouts require real-time data on inventory are crucial for streamlined operations

1. Retrieve all items in a specific warehouse with their current stock percentage
```SQL

```
```python
items_in_warehouse = Item.objects.filter(inventory__warehouse__name='WarehouseName')
```

2.  Find items with specific stock numbers in any warehouse
```SQL

```
```python
low_stock_items = Item.objects.filter(quantity__lt=F('inventory__min_stock'))
```

3. Retrieve all warehouses with freezer facilities
```SQL

```
```python

```

---

### Order Processing
> From order placement to fulfillment, data on product availability, location in the warehouse, and shipping details is essential for timely and accurate order processing

4. Retrieve all orders with customer information and ordered item details
```SQL

```
```python
orders_info = Order.objects.select_related('customer', 'item')
```

5. Find orders placed in the last 7 days
```SQL

```
```python
recent_orders = Order.objects.filter(order_date__gte=timezone.now() - timedelta(days=7))
```

6.  Retrieve total quantity of items ordered by a specific customer
```SQL

```
```python
total_quantity_ordered = Order.objects.filter(customer__name='CustomerName').aggregate(total_quantity=Sum('quantity'))
```

---

### Shipping and Logistics
> Tracking shipments, optimizing routes, and ensuring timely delivery rely on data related to order status, warehouse location, and logistics information

7. Retrieve all transfers with warehouse details and transferred item information
```SQL

```
```python
transfer_info = Transfer.objects.select_related('from_warehouse', 'to_warehouse', 'item')
```

8. Find all transfers initiated in the last 14 days
```SQL

```
```python
recent_transfers = Transfer.objects.filter(from_date_timestamp__gte=timezone.now() - timedelta(days=14))
```

9. Retrieve the quantity of a specific item transferred between two warehouses
```SQL

```
```python
transfer_quantity = Transfer.objects.filter(item__name='ItemName', from_warehouse__name='FromWarehouse', to_warehouse__name='ToWarehouse').aggregate(total_quantity=Sum('quantity'))
```

### Business Intelligence
> Operational improvements relies on collecting and processing various data sets

10. Retrieve the average weight of items in each category
```SQL

```
```python
avg_weight_by_category = Item.objects.values('category').annotate(avg_weight=Avg('weight'))
```

11. Find the top 5 items with the highest current stock percentage
```SQL

```
```python
top_stock_items = Item.objects.order_by('-inventory__stock_percentage')[:5]
```

12. Retrieve the count of items in each warehouse
```SQL

```
```python
items_count_by_warehouse = Item.objects.values('inventory__warehouse__name').annotate(item_count=Count('id'))
```
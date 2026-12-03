# LocalBite Database Design

Primary database: PostgreSQL
Reporting database: MySQL

## Main Tables

1. users
2. customer_addresses
3. restaurants
4. restaurant_staff
5. food_categories
6. menu_items
7. carts
8. cart_items
9. orders
10. order_items
11. payments
12. delivery_partners
13. delivery_assignments
14. order_status_history
15. reviews
16. coupons
17. restaurant_settlements

## Reporting Database

MySQL will be used for separate analytics and imported reporting data.
Reporting imports must not write to the PostgreSQL transaction database.

## Database Rules

- Use an integer or UUID primary key for every table.
- Enforce relationships with foreign keys and appropriate delete behavior.
- Store currency amounts using fixed-point decimal types.
- Store timestamps in UTC and expose local times to applications.
- Use secure password hashing and never store plaintext passwords.
- Use transactions for cart checkout and order creation.
- Maintain historical order item prices and restaurant details.
- Index foreign keys, status fields and frequently filtered timestamps.
- Apply row-level and API authorization checks; database keys alone do not
  provide authorization.

## Data Consistency

- Payment state changes must be validated against the payment provider
  webhook before fulfillment.
- Inventory and order totals must be checked in transactions.
- Delivery assignment must prevent two partners from claiming the same
  order assignment concurrently.

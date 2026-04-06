# Instagram-thrift-store-DB-Design-ER-diagram
This is the ER-diagram of DB designed for Instagram thrift store

This DB is designed for Instagram thrift store. where business requirements are following:-
- keep track of customers orders
- handle both  thrifed and handcrafted products and their inventry
- can handle multiple variantes of same products (like same product with different color and size)
- we can store product specific details like size, category, color and price. 
- one customer place multiple orders
- one order can contain multiple products
- track payments and shipping details

I give my best to make this DATABASE design scalable and normalized the data.

## Entities I used in DB
- **customers** :- stores the detail of the customer
- **addresses** :- stores the address of customer for order shipping
- **categories** :- this stores the different categories 
- **products** :- stores the base product details (like name, category, product_type(thrift, handcraft) )
- **product_options** :- this stores the specific option in which product are avalaible in variants(--e.g. 'Size', 'color', )
- **product_option_values** :- this stores the possible or available values for product options (--e.g. for 'Size': 'M','L','S' ; for color: 'red', 'blue')
- **product_variants** :- this stores the different variants for the same product (For Example: T-shirt M-size Black_color , T-shirt XL-size Black_color)
- **product_variant_option_values** :- this is junction table which map the product_variant with product_option and product_option_value. this used in many-to-many relations .
- **inventory_handicraft** :- this inventory entity keep the stock of handicraft products.
- **inventory_thrift** :- this will keep the inventory of thrift products , becuase often thrift products are unique, and need to store the condition of the thrift products that's why i make different inventory for thrift
- **orders** :- Stores the orders of customers.
- **order_items** :- this allow customer to order multiple product within same order. in this we store the order_id with ordered product_id .
- **payments** :- this helps to track the payment for orders.
- **shipments** :- this store order shipping details. 

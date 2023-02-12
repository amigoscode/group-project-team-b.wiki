# Application Name: dMarkt

The name "dMarkt" represents the digitization of the traditional market where consumers can purchase goods from local stores and receive them through a delivery service. The "d" in "dMarkt" stands for digital, emphasizing the role technology plays in connecting consumers, stores, and delivery drivers. The word "Markt" is a nod to the traditional market, where people gather to buy and sell goods.

The name "dMarkt" fits the application because it accurately represents the core function of the platform - providing a digital marketplace for consumers to purchase goods from local stores. The name is easy to remember, and its simplicity and clear message make it appealing to a wide range of users. Additionally, the name is short and catchy, which makes it easy to share and promotes brand recognition.

In conclusion, the name "dMarkt" is an excellent fit for the application as it accurately represents the platform's purpose and functions, is easy to remember and share, and is a clear and concise name that effectively communicates the message of a digital marketplace.


# Introduction:


This application serves as a middleman between stores, customers, and delivery drivers. It allows customers to easily find and purchase goods from stores near their location, and allows stores to list their goods and offer coupons to customers. It also allows delivery drivers to find stores in need of deliveries and choose which deliveries to accept.

## Features:

* Customers can create an account and search for stores near their location to purchase goods from.
* Customers can purchase goods from a store and leave a tip for the delivery driver through the application.
* Store owners can create an account and list their store on the application, adding and managing the goods they are selling.
* Store owners can create coupons for customers to use to receive discounts on their purchases.
* Delivery drivers can create an account and register as a driver on the application, viewing a map of nearby stores that need deliveries and choosing which deliveries to accept.
* Delivery drivers can filter stores by the salary per delivery to choose deliveries that pay the most.
* Customers can rate and review the store and delivery driver
* Customers can track the status of their order in real time
* Stores can set a delivery zone, so only customers within the zone can make orders.
* Customers can pay online through the application
* Stores can set a minimum order amount for delivery orders
* Stores can set delivery fee or offer free delivery for orders above a certain amount
* Customers can add multiple addresses, so they can choose where to deliver their orders.
* Stores can set the time for delivery and order cutoff time.
* Customers can schedule their delivery for a specific date and time.
* Delivery drivers can rate the store based on the order and delivery experience.
* Customers can leave feedback about the delivery driver.
* Stores can set their own delivery fees, and make the delivery fee visible to customers while they are ordering.






## Getting started:

To use the application, customers and stores will need to create an account.
Delivery drivers will also need to create an account and register as a driver.
Once logged in, customers can search for stores near their location and purchase goods.
Store owners can add and manage the goods they are selling, and create coupons for customers to use.
Delivery drivers can view a map of nearby stores that need deliveries and choose which deliveries to accept.


## User Stories:

* As a consumer, I want to be able to create an account so that I can purchase goods from stores near my house.
* As a consumer, I want to be able to search for stores near my location so that I can easily find a store to purchase goods from.
* As a consumer, I want to be able to purchase goods from a store and leave a tip for the delivery driver through the application.
* As a store owner, I want to be able to create an account and list my store on the application so that customers can find and purchase goods from my store.
* As a store owner, I want to be able to add and manage the goods that I am selling so that customers can view and purchase them.
* As a store owner, I want to be able to create coupons for customers to use so that they can receive discounts on their purchases.
* As a delivery driver, I want to be able to create an account and register as a driver on the application so that I can receive delivery requests from stores.
* As a delivery driver, I want to be able to view a map of nearby stores that need deliveries so that I can choose which deliveries to accept.
* As a delivery driver, I want to be able to filter stores by the salary per delivery so that I can choose deliveries that pay the most.


## API Links

0. User registration:
* POST /api/v1/users/register - creates a new user in the system.
* PUT /api/v1/users/:id - updates an existing user in the system.

1. Login/Authentication:
* POST /api/v1/users/login - logs in a user and returns a JWT token.
* POST /api/v1/users/logout - logs out the current user.

2. Store Management:
* POST /api/v1/stores - creates a new store.
* GET /api/v1/stores - retrieves a list of all stores.
* GET /api/v1/stores/:id - retrieves the details of a specific store.
* PUT /api/v1/stores/:id - updates an existing store.
* DELETE /api/v1/stores/:id - deletes a specific store.

3. Products Management:
* POST /api/v1/products - creates a new product.
* GET /api/v1/products - retrieves a list of all products.
* GET /api/v1/products/:id - retrieves the details of a specific product.
* PUT /api/v1/products/:id - updates an existing product.
* DELETE /api/v1/products/:id - deletes a specific product.

4. Orders Management:
* POST /api/v1/orders - creates a new order.
* GET /api/v1/orders - retrieves a list of all orders.
* GET /api/v1/orders/:id - retrieves the details of a specific order.
* PUT /api/v1/orders/:id - updates an existing order.
* DELETE /api/v1/orders/:id - deletes a specific order.
* PUT /orders/{order_id}/cancel


5. Delivery Management:
* POST /api/v1/deliveries - creates a new delivery.
* GET /api/v1/deliveries - retrieves a list of all deliveries.
* GET /api/v1/deliveries/:id - retrieves the details of a specific delivery.
* PUT /api/v1/deliveries/:id - updates an existing delivery.
* DELETE /api/v1/deliveries/:id - deletes a specific delivery.

6. Tipps:
* POST /deliveries/{delivery_id}/tips


## Conclusion:


This application aims to make it easy for customers to find and purchase goods from stores near their location, for stores to list their goods and offer coupons to customers, and for delivery drivers to find stores in need of deliveries and choose which deliveries to accept. It is designed to improve the experience for all three parties and make the process of buying and delivering goods more convenient and efficient.


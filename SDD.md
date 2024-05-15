## INTRODUCTION

### PURPOSE

The purpose of this document is to build an online system so that people can  share their handmade crafts and sell them to customers, and for customers to easily access it without any trouble.

### SCOPE

The purpose of this website  is to help people with small businesses to share their products and ideas and to create a convenient and easy-to-use platform for users who are interested in these products. 

## SYSTEM ARCHITECTURE


#### COMPONENETS
*  Frontend: This is the user interface (UI) that the crafters and customers interact with. It's built  HTML, CSS, and Javascript.


*  API Layer: This layer acts as a translator between the user interface and the backend services.


*  Business Logic Layer: This is the heart of the system, handling core functionalities. It consists of various modules:

      *  Product Management: Manages product information like adding new crafts, editing details, setting prices, and tracking inventory.

      *  User Management: Handles user registration, login, and profile management for both buyers and sellers.

      *  Order Processing: Takes care of order placement, integrating with a payment gateway for secure transactions, and sending order notifications to 
       buyers and sellers.

      *  Search and Filtering: Enables users to search for products based on categories, price range, or seller.

      *  Security: Implements security measures like user authentication, authorization, and secure data storage to protect user information.


*   Database: This layer stores all crucial website data like :User information (name, email, address),Product details (description, photos, price, stock),Order information (items purchased, customer details, order status)



#### INTERACTIONS

#### SEQUENCE DIAGRAM

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/sequencee3.PNG)

*  User Interaction: Customers browse products, filter results, add items to cart, initiate checkout. Crafters manage their inventory, add new products, and fulfill orders.

*   Frontend-API Interaction: The user interface communicates with the API layer. When a user performs an action (e.g., searching for crafts), the frontend sends a request to the API.

*   API-Business Logic Interaction: The API translates the user request and sends it to the appropriate business logic module.

*   Business Logic-Database Interaction: The business logic module interacts with the database to perform the requested action.

*   Business Logic-API Interaction: The business logic module processes the request and generates a response, The API receives this response and sends it back to the frontend.
 
*   API-Frontend Interaction: The API delivers the response from the business logic layer to the frontend, which updates the user interface accordingly.


#### OVERVIEW
#### CLASS DIAGRAM

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/classs.PNG)

1.   User interacts with the frontend.
2.   Frontend sends a request to the API.
3.   API translates the request and sends it to the appropriate business logic module.
4.   Business logic module interacts with the database to process the request.
5.   Business logic module sends a response back to the API.
6.   API delivers the response to the frontend.
7.   Frontend updates the user interface based on the response.



## DESIGN PATTERNS AND PRINCIBLES

### DESIGN PATTERNS  :

* Observer Pattern: 
This pattern is used for sending notifications to customers about order updates, new product releases, or promotions.
As the observer pattern stablishes a one-to-many relationship where an object  can notify multiple dependent objects about changes in its state. 



* Adapter Pattern:
This pattern is useful when integrating third-party services like a payment gateway or a shipping API that doesn't perfectly match your system's needs.
As the adapter pattern allows incompatible interfaces to work together.



### PRINCIBLES:

#### SOLID PRINCIBLES APPLIED:

* Single Responsibility Principle :
This principle is shown as focusing on one core function like selling your crafts, Don't try to cram a blog, forum, or unrelated products onto the same site.
 

* Open/Closed Principle:
The principle is used for designing the website for easy additions , New product categories, variations, or payment methods shouldn't require a complete website overhaul.


* Interface Segregation Principle:
This principle is useful for catering  to different customer needs , by offering simplified views for quick purchases and detailed information for those who want to learn more about your craft.

## DATA DESIGN

## USER INTERFACE

### WIREFRAME 

### The website's home page :

#### The customer is  able to browse the website swiftly and check out the products , if they are interested in a product they can just click on it to view it's details.


![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/HOME.PNG)


### Details of the product  :

#### The customer is able to examine the details of the desired product , and contact crafter for additional info ,if they decide to purchase the product they can add it the cart, and if their interested they can add it to the wish-list.

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/NECK.PNG)


### A Look into Cart  : 

#### After deciding to purchase  the product add it to the cart then procced to click the "CheckOut" button.
 
![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CART.PNG)


### The order's confirmation process  :


#### To continue with the process the customer shall add their personal details and select their desired payment method , then click the "Place Order" button


![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CONFIRMATION.PNG)


### Order Confirmed  :


#### The order has been placed successfully   , the customer can go back to the home page by clicking "return to home page " button.


![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CONFIRMED.PNG)


## DEPENDENCIES

## INTRODUCTION

### PURPOSE

The purpose of this document is to build an online system so that people can  share their handmade crafts and sell them to customers, and for customers to easily access it without any trouble.

### SCOPE

The purpose of this website  is to help people with small businesses to share their products and ideas and to create a convenient and easy-to-use platform for users who are interested in these products. 

## SYSTEM ARCHITECTURE


#### OVERVIEW

![](https://raw.githubusercontent.com/ayahhajali/online-store-for-selling-handmade-crafts/278e8229e0e75be92b72e7fc7129be482fb225d8/Screenshot%202024-05-18%20191038.png)



#### INTERACTIONS

#### SEQUENCE DIAGRAM
  sequence diagram for placing an order

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/sequencee3.PNG)


#### COMPONENETS
#### CLASS DIAGRAM

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/classs.PNG)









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
### Data base schema:

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/b514f8335b44cbd9fbca15aa3ea58b42f6385b41/Screenshot%202024-05-18%20161151.png)

## USER INTERFACE

### WIREFRAME 

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/PROCCESS.PNG)

### For A More Detailed Representation:

#### The website's home page :

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/HOME.PNG)

####  Crafter registration :

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CRAFTER.PNG)


####  A look into the cart :

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CART.PNG)

####  Order Confirmation :

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CONFIRMATION.PNG)


####  Order Confirmed :

![](https://github.com/ayahhajali/online-store-for-selling-handmade-crafts/blob/main/CONFIRMED.PNG)

#### 1.  The customer is  able to browse the website swiftly and check out the products ,search for products too , and  if they are interested in a product they can just click on it to view it's details.


#### 2. The customer is able to examine the details of the desired product , and contact crafter for additional info ,if they decide to purchase the product they can add it the cart, and if their interested they can add it to the wish-list.


#### 3. After deciding to purchase  the product add it to the cart then procced to click the "Checkout" button.


#### 4. To continue with the process the customer shall add their personal details and select their desired payment method , then click the "Place Order" button


#### 5. When The order has been placed successfully  , the customer can go back to the home page by clicking "return to home page " button ,and stay in contact for more information about the shipping.




## DEPENDENCIES

### External libraries  &  Services

*   shipping & returns


     Consider flat-rate shipping for smaller crafts.
     use eco-friendly shipping options.

*  order management


     Integrating with craft management apps.

*  payment processing


     Prioritize options with strong fraud protection: Since handmade items can be more valuable, consider gateways like Stripe with robust fraud  
     prevention  measures. 
    
  





# Introduction

This document explains the requirements of the automation system for Boun Food Cooperative. Boun Food Coop is a nonprofit organization that collects and sells regional nish food from various producers in Turkey. The cooperative is runned on a voluntary basis by its members who do the purchasing, stocking, packaging and selling of the goods.
The automation system keeps track all of the data of the cooperative and makes it accesible to its members via the Web.

# Types of Users

* **Non-members**: They can browse the products and the producer pages. They can purchase items on-site.
* **Members**: They can browse the products and the producer pages, comment and rate products, volunteer for any work, see the announcements, see the items they bought so far. Also some foods may be sold on a discount to members. Also if they are granted the corresponding permissions from the admins, they can sell items, change inventory levels, define new producers, define new items.
* **Admin**: Admins can approve memberships, dismiss any misbehaving members from the cooperative. They can also grant some members permission to sell, change inventory levels, define new producers, define new items. 
* **Visitor**: Any person (member, or non-member) that visits the website of the cooperative.

# Requirements

* Non-members shall be able to register to become a member. E-mail address shall be used as username. Membership shall become valid only after an admin approves the membership.
* All visitors of the website shall be able to see the products and producers.
* For each item, there shall be a page that includes a description of the item, a photo, information about its producer and how it is produced, its category, price and stock information, and ratings and comments made by members.
* For each producer there shall be a page that includes a description and some photos of the producer.
* Members shall be able to make comments about products and producers.
* Members shall be able to rate products.
* Members shall be able to create a dummy shopping cart just to calculate the total price of the products they plan to buy later on the shop.
* Members shall be able to see the anouncements (messages).
* Members shall be able to create a profile page where they can display personal information.
* Members shall be able to see the list of voluntary work pending. They shall be able to apply to any work they choose and later be informed by the system if they were selected.
* Members who are granted special permission by an admin shall be able to define new producers.
* Members who are granted special permission by an admin shall be able to define new products.
* Members who are granted special permission by an admin shall be able to add items to stock.
* Members who are granted special permission by an admin shall be able to create a shopping session to sell items to a customer. The session contains a list of products, where each product has a weight/quantity so that the total price can be computed. When the session is committed, the system shall deduct the purchased quantities from the stock.
* A member shall be able to see all his past shopping sessions.
* The system shall give a warning to the members if the stock of an item falls below a specific threshold.
* Members shall be able to announce any volunteer work. The announcement should also contain the deadline for the application to the work. The admins shall be able to select members if the number of applicants is higher than the number requested.
* Members shall be able to announce any messages about newly arrived products, discounts, etc... 
* The admins shall be able to approve pending membership requests.
* The system shall be able to create reports/graphs of sales of various products/product categories/producers over a user defined time range.

# Mockups

![](https://github.com/atabn/foodcoop/blob/master/MockLogin.png)
![](https://github.com/atabn/foodcoop/blob/master/MockTopMenu.png)
![](https://github.com/atabn/foodcoop/blob/master/MockMember.Ops.png)
![](https://github.com/atabn/foodcoop/blob/master/Volunteer.png)
![](https://github.com/atabn/foodcoop/blob/master/MemberRights.png)
![](https://github.com/atabn/foodcoop/blob/master/Sale1.png)
![](https://github.com/atabn/foodcoop/blob/master/Sale2.png)
![](https://github.com/atabn/foodcoop/blob/master/Sale3.png)
![](https://github.com/atabn/foodcoop/blob/master/Sale4.png)


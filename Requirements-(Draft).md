# Introduction

This documentation is about the draft Requirements Specification for a food cooperative. A food cooperative is an organization that collects (mostly nish) food from different producers and sells them to its members.

# Definitions

There are 3 different memberships in a food cooperative:
* **Standard members** can purchase food and take a role in volunteer activities.
* **Gold members** can add foods/producers to the system and earn small commissions from sales of that type of food/producer.
* **Supervisor members** have additional rights like promoting members to an upper level group, or being able to see some global reports about the coop.

**Producers** are people/organizations that produce food. A producer may or may not be a member.

**Members** will login to the system by using their e-mail address and password. A new member will start as **standard member** and then later may be promoted by a **supervisor** when he has enough points. Buying some food or doing any volunteer work lets the member earn some points.

# Requirements

* The system shall announce any work that needs to be done and members shall be able to volunteer for that work.
* Members will have personal pages where they expose some personal information about themselves. They should be able to restrict parts of this page to public access.
* Gold members and above may introduce(define) producers to the system. Each producer shall have a page that describes it.
* Members shall be able to see all items in stock. Each item shall have a description that gives information about the item: price, size, category, producer, production type (organic, free ranch etc.), quantity left in stock.
* Members shall be able to purchase items on stock. The price of an item is calculated as the product of the unit price and weight/quantity. A shopping cart may consist of many items and total price shall be calculated as the some of all items.
* Payments shall be done by external means. After a member checks out his shopping cart, the system should reserve the purchased food for this member (reduce them temporarily from stock), than wait the payment to be done externally, and after the payment is done it shall reduce the food **permanently** from stock. 
* Members shall be able to rate/comment the items.
* The system shall issue a warning if the stock of an item is too low.
* The system shall have a news page that contains announcements about the cooperative.
* The system will generate reports associated with total sales of an item, of a producer, or all sales for selected time intervals. The financial informations shall only be exposed to gold members of the cooperative. 
* The system shall have an 'About Us' page that explains some general information about the cooperative.

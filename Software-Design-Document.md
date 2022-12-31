# **1. INTRODUCTION**

***

# **2. ARCHITECTURE DESIGN**

***

**2.1. SYSTEM DESIGN APPROACH**

***

**2.1.1. CLASS DIAGRAM**

***
![Blank diagram](https://user-images.githubusercontent.com/116163609/210136907-6bcbf548-eb85-4943-9d4e-bfbae30bc818.png)


**2.2. ARCHITECTURE DESIGN OF APPLICATION**

***

**2.2.1. MAIN PAGE**

***

> Summary: This page is used by users. The user sees the purpose of the site and what it is used for. The user can access the gas and frequently asked questions page through this page.

> Actor: User

> Basic Sequence: 

> *  The user must have a device with an internet connection to access the site.


> *  The user can access the gas page and frequently asked questions page.


> * The user can leave the site.

> Exception: None

> Post Conditions: None


**2.2.2. GAS PAGE**

***

> Summary: The user can find the most suitable gas price on the route he will go.
On this page, the user can select the type of gas and brand of gas station.

> Actor: User

> Basic Sequence: 

> * The user must have a device with an internet connection to use the page.


> * The user must activate their location on their device connected to the internet.


> * User can filter about gas after determining his route.

> Exception: 

> * The user may not be able to find the gas station brand they want to buy gas.


> *  If the user does not open the instant location, the system will not work.

> Post Conditions: The user accesses the desired information.


**2.2.3. FREQUENTLY ASKED QUESTIONS**

***

> Summary: The user accesses the answers to the questions generally asked for the system.

> Actor: User

>Basic Sequence:

>* The user finds the necessary answers about the questions that can be asked.

>Exception: None

>Post Condition: None

**2.3. Activity Diagram**

![Blank diagram (1)](https://user-images.githubusercontent.com/74159943/210140128-8faa88df-7e07-423b-ba56-82a8790c372f.png)



# **3. USE CASE REALIZATION**

***

**3.1. BRIEF DESCRIPTION OF FIGURE**

***

![Ekran Resmi 2022-12-30 15 18 25](https://user-images.githubusercontent.com/59182323/210069544-ace50520-a5a6-4327-8796-6c8cc4e17960.png)

> The general scheme of our project is shown above.

**3.1.1. GRAPHICAL USER INTERFACE (GUI)**

***

>   GUI design represents the link between the actors and the system. There are three subsystems in GUI design. These are Main Page, Gas Page and Frequently Asked Questions. Main Page is the first page that the user will reach and its content includes general information of our site. Our Gas Page is the page that will help users find the most suitable gasoline they can buy on the route they go. In the Frequently Asked Questions, it is the page where users can find answers to questions that may be asked.
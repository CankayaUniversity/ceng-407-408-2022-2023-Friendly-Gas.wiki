# **1. INTRODUCTION**

***
# **1.1. PURPOSE**
> These files includes informations about how to create a new application with the collaboration of google maps and how to use navigation in your application and using that with full efficiency and this project have informations about the how can you pull informations on the other websites and how can you process the data and using it for your own application with a process of data and constantly updating the data’s values.
***
# **1.1.1. SCOPE OF THE PROJECT**
> The purpose of our project’s SDD documents is to explaining and giving detailed information about the main things and keywords which we will use to build our project and knowledge about how we will applicate them together.The more detail about will be given in the Glossary part.
***
# **1.1.2. GLOSSARY**



TERM | DEFINITION
-- | --
Navigation | Navigation is the system that enables us to reach the destination in the shortest and fastest way. Thus, even if we have never been to an address before, we can easily reach an address without asking for the address and without getting lost.
GOOGLE API | The Google Ads API lets developers build applications that interact directly with the Google Ads server. With these applications, advertisers and third parties can more efficiently and creatively manage their large or complex Google Ads accounts and campaigns.
Gas Types | We typically see three types of gas at your local gas station. They're distinguished by their octane rating, which serves as a measure of a fuel’s stability. The higher the octane rating, the greater the pressure the fuel can withstand.
Gas Brands | Gas brands is a term for different supplier for the gas types and these suppliers prices or gas types can be different about the places where gas stations are or  where they can supply their gas.
FAQ | List of questions that people often ask about a particular product or site on the internet and the answers to the questions.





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

![image](https://user-images.githubusercontent.com/74159943/210140223-5783b7f4-24b5-4bff-8e1c-29659dcc3016.png)


# **3. USE CASE REALIZATION**

***

**3.1. BRIEF DESCRIPTION OF FIGURE**

***

![Ekran Resmi 2022-12-30 15 18 25](https://user-images.githubusercontent.com/59182323/210069544-ace50520-a5a6-4327-8796-6c8cc4e17960.png)

> The general scheme of our project is shown above.

**3.1.1. GRAPHICAL USER INTERFACE (GUI)**

***

>   GUI design represents the link between the actors and the system. There are three subsystems in GUI design. These are Main Page, Gas Page and Frequently Asked Questions. Main Page is the first page that the user will reach and its content includes general information of our site. Our Gas Page is the page that will help users find the most suitable gasoline they can buy on the route they go. In the Frequently Asked Questions, it is the page where users can find answers to questions that may be asked.

# **4.REFERENCE**

***

[1] https://support.google.com/google-ads/answer/2375503?hl=en#:~:text=The%20Google%20Ads%20Application%20Programming,savvy%20advertisers%20and%20third%20parties

[2] https://www.basarsoft.com.tr/en/what-is-navigation/

[3] [Erle, S., Gibson, R., & Walsh, J. (2005). Mapping hacks: tips & tools for electronic cartography. " O'Reilly Media, Inc.".p59](https://www.chase.com/personal/auto/education/maintenance/types-of-gas-for-cars)

# **1. INTRODUCTION**

***
# **1.1. PURPOSE**
> These documents for SRS explains how can you implement the datas which you will take from another websites and Google API for the map and navigation.What are the beyond on this implementation action and which software requirements we will need for the implement these datas and informations for our project.After all these actions how can we meet that informations and the service we want  to give the customers and requirements for this meeting.

***
# **1.1.1. SCOPE OF THE PROJECT**
> The goal of this project is giving people a chance to do travel with a cheaper opportunities or if they want better opportunities , changes for the every person needs.With this goal we want the achieve the most reliable economic situations before they starting to travel and how much are they gonna spent on this travel and how can we take this price to a lowest price or a better quality and most higher price however the customers want.Our application just shows the different options for our customers and there is only thing left for our customers just picking the route.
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

# **2. OVERALL DESCRIPTION**

***
# **2.1. Product Perspective**

 
> In our time when the internet is used intensively, almost every need can be done from the internet. While using the internet, whether it is a shopping, daily data or how to reach any place, it is useful from internet sites. When accessing any website, the desired information can be accessed in a very short time by entering a few data suitable for the purpose. Today, when commercial competition is intense, individuals want to find cheaper places to buy the things they want via the internet. 

 > Within the scope of this project, the main purpose is to provide visual information that will enable the user to find the most suitable place for the price of a particular product. The site within the scope of the project is gasoline or diesel, which is the basic need of transportation, which is one of the most widely used commercial needs today. The abundance of vehicles for both commercial and individual use and the constant need for fuel of these vehicles make the need for information about fuel prices permanent. 

 > The need to know the price of the fuel needs of individuals will increase the interest in platforms that will provide this information, as well as websites. The need for such websites also requires the storage of commercial information and their instant use. Today, fuel prices are under the control and control of the administration and the free market does not have the opportunity to change these prices too much. However, vehicle users want to know even these differences, which are small in this area where the price fluctuation in the market is very low. 

 > The main purpose of this project is to provide the user's economic benefit by presenting these prices, which are slightly different in fuel prices, to the user's information. As with many products, consumers have brand loyalty or preference for choosing the most suitable petroleum product for themselves in petroleum products. Petroleum products of the brand can be sold at different prices. With this project, it is aimed that consumers with brand loyalty will also use this website. This website is based on the idea of providing the intended data as soon as possible with very little need to enter information. The user will be able to see the sales prices of petroleum products on his route without the need for any other data entry after entering the destination by allowing him to use his own location.


# **2.2 Product Functions**

> In order to access this website, the user will first search by entering the site name information from the web browser and click on the link that comes as a result of the search to access the site. 

> After accessing the site, the site will automatically send the user a request for permission to use the data information. 

> After allowing the user to follow his current location as long as he is on the site page, the site will open a section asking the user for the type of fuel, depending on his preference, and the user will be able to select one or more fuel types in this section. 

> After this choice of the user, the site will open a window with the fuel brands that this user may prefer, and the user can mark the fuel brand that he/she prefers and that he/she constantly uses, or one or more brands that he/she may prefer.

> If the user does not mark any brand, it will be considered that all brands have been selected. After these stages, if the user's location is centered on the map and the place he wants to go is entered, if no place is entered in this direction, the prices of the fuel stations and their products within a hundred kilometers of each direction will be seen on the map.

# **2.3 Overview Requirements**

> - To use this website, users must have access to a computer, Tablet or a phone and those devices to the Internet.
>- Users do not need to be registered to enter the site.
>- In order to use this site in the most effective way, the user must know English.
>- The user's location information must be turned on when using the site and must allow sharing this location information with the site.
>- The user must enter the address of the place they want to go to the site
>- User can select fuel type
>- The user can select the preferred brand

# **2.4 Constraints**

> - The accessibility and usability of websites and web applications for older people are not exist
>- For the people who has hearing or vision declines, there are no transcripts, captions, and low background sound.
>- Updating of fuel prices with instant change in data warehouses of rapid current change.


***

# **3. REQUIREMENTS SPECIFICATION**

***

# **3.1. Interface Requirements**

***
# **3.1.1 User Interfaces**
> The user interface of the system is easy to use and understand. The user interface is the website we designed to show gas prices and the location of the gas station. When the user logs in to the page, after entering the maps location, he will be able to see the price of the most suitable gas station on the route he will go. Thus, the user will have the opportunity to see the lower gasoline price.
# **3.1.2 Hardware Interfaces**
> Our web system can be accessed via computers, mobile devices and tablets. In order to use our site, the location information must be accessible on the user's device. Computers, mobile devices and tablets must or should have hardware that provides location information.
# **3.1.3 Software Interfaces**
> Since our system is a website, the data required for the system will be automatically provided by the GOOGLE API by using the necessary website tools. GOOGLE API is the APIs that Google provides to us to retrieve data from Google's applications or websites. The GOOGLE API will help us obtain maps, location and petrol station data that will be required on our site.
# **3.1.4 Communications Interfaces**
> Although the system does not seem very complicated because our system does not have many interfaces, the services running on the back of the system are of great importance. Because these services take part in almost all the functioning of the system. If one of these services fails, interaction with the user may also be problematic.
# **3.2. Detailed Description of Functional Requirements**

***

# **3.2.1 Use Case**
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><p class="MsoNormal" style="margin: 0cm; font-size: medium; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><o:p> </o:p></p>

USE CASE TITLE | DESCRIPTION
-- | --
MAPS | Represents google map.
DEVICE | Represents the device that the user will access the website.
SELECT BRAND | It contains the brand from which the user will buy the gasoline.
FILTER | It helps the user to select the gasoline type and brand.
SELECT FUEL TYPE | It contains the types of gasoline that the user will choose.
LOCATION INFO | Represents the location of the user.
GAS INFO | Represents gas prices and location of petrol stations.
GOOGLE API | Represents Google data.
FAQ | Represents the values ​​of frequently asked questions.
LOGIN | Represents the login process of the admin page.

<p class="MsoNormal" style="margin: 0cm; font-size: medium; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><o:p> </o:p></p></html>

# **3.2.2. Use Case Diagram**

# **3.2.2.1 General Use Case Diagram**

![Ekran Resmi 2022-12-17 20 24 07](https://user-images.githubusercontent.com/59182323/208253923-6eb24a47-2715-4090-a22c-c426989d269f.png)

# **3.2.2.2 Location Use Case Diagram**

![Ekran Resmi 2022-12-17 17 53 27](https://user-images.githubusercontent.com/116163609/208250866-0ce0a2fe-1e12-47fd-8d36-72f525e44315.png)

# **3.2.2.3 Filter Use Case Diagram**

![Ekran Resmi 2022-12-17 19 01 15](https://user-images.githubusercontent.com/116163609/208250883-444d1879-9729-4614-96de-b8072633d963.png)

# **3.2.2.4 Admin Use Case Diagram**

<img width="1195" alt="Ekran Resmi 2023-05-05 20 07 48" src="https://user-images.githubusercontent.com/116163609/236522412-21c36566-978c-420a-a033-6d9a21ceac73.png">

# **3.2.2.5 Login Use Case Diagram**

<img width="1207" alt="Ekran Resmi 2023-05-05 20 10 33" src="https://user-images.githubusercontent.com/116163609/236522725-d1123f8b-ce1a-4e6d-bebb-8646c6a81269.png">


# **3.2.2.6 FAQ Use Case Diagram**

<img width="1207" alt="Ekran Resmi 2023-05-05 20 12 19" src="https://user-images.githubusercontent.com/116163609/236523035-24f62ce7-8d4e-4207-9471-9cb2c00d7d8d.png">


# **3.2.3 Use Cases**
# **3.2.3.1 Maps**
![Ekran Resmi 2022-12-10 19 35 57](https://user-images.githubusercontent.com/59182323/206865348-76eeffff-027e-4779-8738-4b1e286b7cfa.png)

# **3.2.3.2 Location Info**
![Ekran Resmi 2022-12-10 19 37 47](https://user-images.githubusercontent.com/59182323/206865417-a1248ebd-11d8-4541-aeeb-7494fbe75313.png)

# **3.2.3.3 Gas Info**
![Ekran Resmi 2022-12-10 19 39 07](https://user-images.githubusercontent.com/59182323/206865460-c03e725d-9225-4702-9cbc-a092e0c0dcf1.png)

# **3.2.3.4 Google API**
![Ekran Resmi 2022-12-10 19 39 57](https://user-images.githubusercontent.com/59182323/206865518-83f599bf-6183-4481-a9ee-0428d221e3d0.png)

# **3.2.3.5 Device**

![Ekran Resmi 2022-12-17 20 08 33](https://user-images.githubusercontent.com/59182323/208253411-1ec19d9b-3995-4d32-ab65-655b33c1bf4c.png)

# **3.2.3.6 Select Brand**

![Ekran Resmi 2022-12-17 20 09 03](https://user-images.githubusercontent.com/59182323/208253426-e309665d-8413-4dc3-8cae-265191eab02b.png)

# **3.2.3.7 Filter**

![Ekran Resmi 2022-12-17 20 09 28](https://user-images.githubusercontent.com/59182323/208253439-4d1430e5-6eb7-4bd1-87a6-9b55c5ae7f79.png)

# **3.2.3.8 Select Fuel Type**

![Ekran Resmi 2022-12-17 20 10 13](https://user-images.githubusercontent.com/59182323/208253462-62e8337b-eed2-4abc-8578-d120950fec29.png)

# **3.2.3.9 FAQ**

<img width="484" alt="Ekran Resmi 2023-05-05 20 34 00" src="https://user-images.githubusercontent.com/116163609/236527176-d3736f92-285b-43c0-9ebe-8bcc42058b3b.png">

# **3.2.3.10 LOGIN**

<img width="484" alt="Ekran Resmi 2023-05-05 20 39 26" src="https://user-images.githubusercontent.com/116163609/236528163-81c8ac85-4f85-45c4-8bd0-c8b998ab12ad.png">

# **4.REFERENCE**

***

[1] https://support.google.com/google-ads/answer/2375503?hl=en#:~:text=The%20Google%20Ads%20Application%20Programming,savvy%20advertisers%20and%20third%20parties

[2] https://www.basarsoft.com.tr/en/what-is-navigation/

[3] [Erle, S., Gibson, R., & Walsh, J. (2005). Mapping hacks: tips & tools for electronic cartography. " O'Reilly Media, Inc.".p59](https://www.chase.com/personal/auto/education/maintenance/types-of-gas-for-cars)

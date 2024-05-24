# Software Requirements Specification for Online Ticket Purchasing Application

***

**Prepared by**

Fuad Al Mamun - 221 1507 042  
Md. Rakibul Hasan - 211 1127 642
  
  
  


North South University 
Software Engineering (CSE - 327)  
15 May 2024

***

# **Chapter 1**


## Introduction:  
In our daily life we travel a lot. But the foremost condition to travel is to buy tickets but in our tight scheduled life we don’t have that time to buy tickets manually. Instead of manually buying tickets, if it can be done online then it will be a great help for us.  
### 1.1 Purpose   
To Create a “Online Ticket Purchasing” web application, our main purpose is to provide online tickets of different bus companies, ticket booking, and ticket reservations. Our main focus is to create a convenient, efficient and user friendly platform where everyone can buy tickets easily without any hassel.  
### 1.2 Intended Audience   
* Developers 
* Passengers
* Travel Agencies
###  1.3 Intended Use   
* Developers: Those responsible for maintaining and updating the technical aspects of the system.
* Passengers:  These are the primary users of the system who would be booking tickets for their bus travels. They might range from occasional travelers to frequent commuters.
* Travel Agencies: Agencies that sell bus tickets as part of travel packages or for specific routes may also be part of the audience.

### 1.4 Product Scope  
Basically this web based application is for the people who are going to travel. This is a completely new application that we will build from scratch which will contain some features and will ease up the sufferings of the people who buy tickets offline.  
Benefits of this web application:   
1. Users can buy tickets online.  
2. Users can book tickets for the upcoming days.  
3. Users can see the ticket’s price of different bus companies.   
4. Users can  compare ticket prices between two bus companies.  
5. Users can cancel his/her booking at any time with some conditions.  
6.  Users can see the bus company’s reviews.  
  
  
Objective of our web application is to:   
1. Give online ticket purchasing service to everyone.  

Goals:   
1. Our goal is to ensure that no-one would bear any suffering in order to buy a ticket.   
2. We will provide online service so that users don’t have to go to bus counters to buy tickets.  

### 1.5 Risk Definition   
1. For unstable network connection, purchasing tickets can be interrupted.  
2. Too many server requests is not controllable for the server.  
3. Too many users at the same time can cause server traffic.  


# Chapter 2 
## Overall Description  
We are going to build a web based application that will provide its user a very friendly user interface to buy tickets. It will be a common platform for service takers (Passengers) and service providers (Bus Companies, Travel Agencies). This is completely a new product and we are going to build it from scratch.   
### 2.1 User Classes and Characteristics   
This web based application helps passengers to buy his/her tickets at any time. This application is user friendly so anyone can use it for their emergency.   
* Users can be ordinary passengers.  
* Users can be a professional traveler.  
* Users can be staff of travel agencies.  
* Users can be staff of bus companies.   

### 2.2 User Needs   
Any passenger will be using this web application if needed. If they need to buy or book tickets for their upcoming event they will find those services on our platform. On the other hand, they can see the latest price of tickets, compare those prices with each other, and see reviews of different bus services or travel agencies.  
### 2.3 Operating Environment   
Operating environment for the COVID-19 help service is as listed below.   
* Operating system: Any kind of OS which supports browsing.   
* Database: SQLite.   
* Platform: HTML, CSS, JavaScript, PHP, Tailwind Framework.  

### 2.4 Constraints   
* We have to develop the application using php and css language.   
* The developed system must work in the client’s operating environment, which can be WIndows or any OS.  
* We have to finish the project within 15 days.   

### 2.5 Assumptions   
* Users can read and write English.   
* Users have devices that support internet service.   
* Users have an internet connection.   
* Users are familiar with web browsing and can interact with websites.  

# Chapter 3  
## Requirements   
### 3.1 Functional Requirements   
1. As a user   
I want to buy a ticket  
so that I can travel to my destination  

Confirmation   
* User has to select the date and time.  
* If any seats are free on that day and time, the system will show the available seats of each bus available with a buying option.  
* If there are no seats available on that day and time, the system will show a message saying “No seats available.”  
2. As a user   
I want to book a ticket   
so that I don’t have to worry about my travel  

Confirmation   
* User has to select the date and time.  
* If any seats are free on that day and time, the system will show the available seats of each bus available with a booking option.  
* If there are no seats available on that day and time, the system will show a message saying, “No seats available.”  
3. As a user   
I want to compare ticket price  
so that, I can get the best deal  

Confirmation   
* User has to select two bus services, date and time  
* The system will show those two buses' available seats and their prices.  
4. As a travel agency owner   
I want  to show my agency’s offers  
so that I can attract passengers to book my agency  

Confirmation   
* User has to provide their offer and condition  
* The system will show their offer on the home page as their rating.  
5. As a bus company owner  
I want to include my bus service  
so that I can increase my service rate.  

Confirmation  
* User has put his bus company name, their service area and ticket price for each service area  
* The system will then show their bus service according to the user's search criteria.   

### 3.2 Non Functional Requirements   
Performance Requirements:   
* The system must not accumulate high numbers of users without any fault.   
* Response to any kind of interaction must take no longer than 3 seconds to appear.  
Security Requirements:   
* The system will use a secure database.   
* Normal users can just read or write information but they can not edit or modify existing information.   
Error Handling:   
* OS must handle expected or unexpected errors in ways that prevent loss in information and long downtime period.   
Safety Requirements:  
* System use must not cause any harm to human users.  


# Appendices  
## Appendix A   
### Glossary   
SRS: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.   


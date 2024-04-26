# **MySQL Database Service**

**## Overview**

This page details the operations and management of the MySQL database service that we used in our project. The MySQL database stores critical data (The name of the attractions,the parent companies,prices for Singaporean/Non-Singaporean, Senior/Adult/Child,historial pricing data and predictions data).

## **Setup**

This section guides you through the initial setup and deployment of the MySQL database within a Docker container.

**### Requirements**

- Docker and Docker Compose should be installed on your system.
- Access to the project's repository containing the Dockerfiles and docker-compose.yml.

**### Deployment Steps**

**Firstly,clone the repository:**
You should ensure that you have the latest version of the project repository cloned to your local machine or server.

**Next,navigate to the project directory:**
You should change into the directory containing the docker-compose.yml file.

**Set up and get the container running:**
You should execute the following command ‘docker-compose up -d mysql_db’.
You can verify that the Container is running by using ‘docker ps’ to ensure the MySQL container is set up and running without any kinds of errors.

**# Configuration Files**
‘docker-compose.yml’ contains the service definition and environment variables.

**# Database Schema**

The initial structure and seed data are defined in init.sql.

**Tables that we used:**
1. companies: Stores information about companies.
2. attractions: Lists different attractions.
3. company_attraction: Links companies and attractions.
4. prices: Historical pricing data.
5. predictions: Predicted future prices.

## **Database Structure and Content Overview:**
### **1. Companies Table:**
This stores information about MFLG and its competing companies.
Data Columns: id, name of companies

<img width="338" alt="image" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158256485/95c4d226-5141-4623-bc91-b91c21305720">

### **2. Attractions Table:**
This stores details about attractions.
Data Columns: id, name of attractions in relation to the companies of the same id

<img width="348" alt="image" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158256485/574fe393-514b-4b4a-97b1-7b5e3b21795a">

### **3. Company_Attraction Table:**
This table establishes the relationships between all the companies and the attractions under them. Each row links a company to an attraction to indicate what the companies are responsible.
Data columns: company_id, attraction_id [Composite Primary Key]
company_id: Links to the id in the companies table.
attraction_id: Links to the id in the attractions table.
The columns together form the primary key for the Company Attraction Table, ensuring each combination is unique.

<img width="627" alt="image" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158256485/33ec7883-11dd-493d-bb0d-fcc00e5d8fff">

### ** Prices Table:**
This stores the pricing information for each attraction,characterised by the year and whether the price is for an adult or senior or not. It includes historical data from 2012 which we sourced online, as well as current prices.
Data Columns: attraction_id,year,isAdult,price [Composite primary key]
attraction_id: The attraction that is linked to the attractions table.
year: The year for which the price is applicable.
isAdult: Boolean flag indicating whether the price is for adults (true) or not (false).
price: The actual price in decimal format.
The columns attraction_id,year and isAdult form the primary key for the Prices Table, ensuring each combination is unique.

<img width="631" alt="image" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158256485/2a9d40a0-a82f-4e42-89ba-25c844ed70cd">

**# Security Configuration**
Environment Variables:
MYSQL_ROOT_PASSWORD is the password that you will be using for the MySQL root account.
MYSQL_DATABASE is the names of the database that will be created on image startup.
MYSQL_USER and MYSQL_PASSWORD are the user and password for you to be granted permission for database.
**MYSQL_ROOT_PASSWORD:** root_password
**MYSQL_DATABASE: **sg_attractions
**MYSQL_USER:** user
**MYSQL_PASSWORD:** password
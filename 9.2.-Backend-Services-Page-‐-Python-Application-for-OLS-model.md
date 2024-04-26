# Python Application (OLS Model)

## Overview

This page details the set up and deployment as well as the operational details of our Python application. The model will be  processing the given historial pricing data and generate future prices for the front end to fetch.

## Setup

This section will guides you through the initial set up 

**Requirements:**
Latest version of Python should be installed on your computer.
Access to the project's repository containing the Python scripts and the requirements.txt file.

**Libraries:**
‘pandas’ for reading of the data from your MySQL database and the CSV files in your data fetching and preprocessing steps.
‘mysql-connector-python’ for connecting to the MySQL database (Refer to Backend Services Page ‐ MySQL Database Service).
‘scikit-learn’ for building and the training of your linear regression model to help you predict future ticket prices,processsing of the data to fit it to the model and evaluate the model to make predictions and lastly save it to be deployed again.

**Installation:**
Install the required Python libraries using pip:
`pip install -r requirements.txt`

**Source Code Structure**
model.py is the file for fetching of the data,data processing,linear regression model training and prediction.

### Deployment Steps
**Containerisation**

Dockerfile

`FROM python:3.9
WORKDIR /app
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt
COPY . /app/
CMD ["python", "model.py"]`

**Building & Running the Python service**

Run the following command in the directory containing the Dockerfile to build the Docker container:
`docker-compose build model`

Run the following command to deploy the service:
`docker-compose up -d model`

# Operation

1. Data Fetching: Connects the service to mysql_db to fetch the pricing data.
2. Data Preprocessing: Includes cleaning, normalization, and transformation of data to prepare for modeling.
3. Model Training: Training the linear regression model using the processed data.
4. Prediction Generation: Predicting of future prices based on the model and storeing these predictions back in the prepared MySQL database.


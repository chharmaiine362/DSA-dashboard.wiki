# **Project Overview**

Our backend system facilitates competitive pricing analysis and optimisation by utilising MFLG’s historical pricing data combined with our predictive analytics. We want to maintain pricing competitiveness and provide insights for a swift strategic decision-making process.

# **Architecture Summary**

The backend system is comprised of three primary components:

**MySQL Database (mysql_db)** - The relational database that houses historical pricing data of the attractions that we got 
**Python Model Application (model)** - Our service that does pre data processing, fits our models, and predicts future prices.
**Data Generation (data.json)** - The outcome of the model application which is a JSON file containing processed data for the frontend visualisation.
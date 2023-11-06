Welcome to the sfguide-data-engineering-with-snowpark-python wiki!


Exploring the 1st py file functions:

###  **import time **  -----This time module is used to work with time .Actions such as retrieving current time,waiting during code execution  and measuring the efficiency of the code .this module deals with time attributes such as seconds,microseconds,hours,minutes and tzone.
### This module lacks date attibutes and thus cannot be used with date 

###** Date time **module represents both date and time

```from snowflake.snowpark import session```

Snowpark is developer experience that provides an reference API for querying and handling data. Snowpark simplifies the process of building complex data pipelines and allows you to interact with Snowflake directly without moving data to the system where the application code runs.

Establishes a connection with the snowflake database and provides methods for creating dataframes and accessing objects for working files in stages

* create the dictionary with values and names
* pass the dict to session builder(session.builder.configs) method to return a builder object that has these connection 
* call the create method of the builder to establish the session


from snowflake.snowpark import Session

connection_parameters = {
    "account": "<< Account Name >>",
    "user": "<< User Name >>",
    "password": "<< Password >>",
    "warehouse": "COMPUTE_WH",
    "role": "ACCOUNTADMIN",
    "database": "S3_TO_SF_SNOWPIPE_DB",
    "schema": "PUBLIC"
}

session = Session.builder.configs(connection_parameters).create()

After session is created, u can then proceed to utilize Snowpark in your application

the session object serves as a handle for interacting with the snowflake database  and allows u to execute various  operations  such as creating tables,reading data, and running queries

by calling the appropriate methods on the session object ,you can perform these operations and work with your data in the snowflake database using snowpark

# Different Method present inside the Session
print("Session Current Account:",session.get_current_account())
print("Session Current Database:",session.get_current_database())
print("Session Current Role:",session.get_current_role())
print("Session Current Schema:",session.get_current_schema())
print("Session Current Warehouse:",session.get_current_warehouse())
print("Session Current Fully Qualified Schema:",session.get_fully_qualified_current_schema())
print("Session query history:",session.query_history())
print("Session imports:",session.get_imports())
print("Session packages:",session.get_packages())
print("Session stage details:",session.get_session_stage())

 








***

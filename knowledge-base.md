Welcome to the sfguide-data-engineering-with-snowpark-python wiki!


Exploring the 1st py file functions:

###  **import time **  -----This time module is used to work with time .Actions such as retrieving current time,waiting during code execution  and measuring the efficiency of the code .this module deals with time attributes such as seconds,microseconds,hours,minutes and tzone.
### This module lacks date attibutes and thus cannot be used with date 

###** Date time **module represents both date and time

```from snowflake.snowpark import session```

Snowpark is developer experience that provides an reference API for querying and handling data. Snowpark simplifies the process of building complex data pipelines and allows you to interact with Snowflake directly without moving data to the system where the application code runs.

Establishes a connection with the snowflake database and provides methods for creating dataframes and accessing objects for working files in stages

If you have completed all necessary queries and no longer require the session to be active, you can close the session by invoking the close() method of the Session object. This method not only terminates the session but also cancels any ongoing queries associated with the session. So, if you wish to release the resources and connections associated with your session, it's advisable to call the close() method.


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



----------------------------------------------------------------
-----------------------------------------------------------------
list of strings
POS_TABLES = ['country', 'franchise', 'location', 'menu', 'truck', 'order_header', 'order_detail']
CUSTOMER_TABLES = ['customer_loyalty']

---------------------------------------------------------------


****def load_raw_table(session, tname=None, s3dir=None, year=None, schema=None):session.use_schema(schema)****


load_raw_table is a function which accepts parameters .session,tname.s3dir .year.schema---all are parameters
session.use_schema(schema)---Specifies the active/current schema for the session.

Why None is given ???????????????? as type of variables
==================================================================================== 
if year is None:
        location = "@external.frostbyte_raw_stage/{}/{}".format(s3dir, tname)
    else:
        print('\tLoading year {}'.format(year)) 
        location = "@external.frostbyte_raw_stage/{}/{}/year={}".format(s3dir, tname, year)
===============================================================================================

Above piece of code explained as below
location = "@external.frostbyte_raw_stage/{}/{}".format(s3dir, tname)------here external stage is being referenced and placeholders specified by curly braces are filled by the .format method with parameters
The format() method formats the specified value(s) and insert them inside the string's placeholder. The placeholder is defined using curly brackets: {}

The format() method is a powerful tool that allows developers to create formatted strings by embedding variables and values into placeholders within a template string. This method offers a flexible and versatile way to construct textual output for a wide range of applications


---------------------------------------------------------------------------------------------------------------------
df = session.read.option("compression", "snappy") \
                            .parquet(location)
    df.copy_into_table("{}".format(tname))
================
The session.read() is a method used to read data from various data sources such as [CSV], [JSON], [Parquet], [Avro], [ORC] [JDBC]. It returns a DataFrame or Dataset depending on the API used.









***


![ntile](https://github.com/Bhawnatheexplorer84/sfguide-data-engineering-with-snowpark-python/assets/146433046/090a768e-4a78-4555-b188-83e5f7153176)
𝐒𝐜𝐞𝐧𝐚𝐫𝐢𝐨: 𝐄𝐦𝐩𝐥𝐨𝐲𝐞𝐞 𝐒𝐚𝐥𝐚𝐫𝐲 𝐀𝐧𝐚𝐥𝐲𝐬𝐢𝐬. Suppose you have a DataFrame containing information about employees, including their departments, names, and salaries. You want to analyze the salary distribution and assign a quartile rank to each employee based on their salary.

🧠 In this example, the ntile function is used to assign quartile ranks to employees based on their salaries. The num_buckets parameter is set to 3, indicating that we want to divide the data into 3 quartiles. The resulting DataFrame, df_with_quartile, will contain a new column, "quartile_rank," indicating the quartile rank assigned to each employee.

🧠 The quartile rank is determined based on the salary order, with 1 being the lowest quartile and 3 being the highest quartile. This information can be valuable for understanding the distribution of salaries within the organization and identifying employees in different salary ranges.

Remember, in the world of big data and analytics, even small functions like translate can make a BIG difference! 🔍✨

from snowflake.snowpark.functions import *
from snowflake.snowpark.window import window

data = [("IT","John",60000),
("Admin","Alice",75000),
("Sales","Bob",80000),
("Marketing","Eva",90000),
("IT","Charlie",100000),
("Sales","Diana",11000),
("Sales","Frank",12000),
("Sales","Grace",13000),
("Marketing","Hank",14000)]

#create a dataframe with sample data

columns = ["department","Employee name","salary"]
df = session.createDataFrame(data,columns)

# use ntile function to assign quartile ranks
num_buckets= 3 # no of quartiles
df_with_quartile = df.withcolumn ("quartile_rank", ntile(num_buckets).over(window.partition_by('department').order_by(col('salary'))))

#show the results
df_with_quartile.show()
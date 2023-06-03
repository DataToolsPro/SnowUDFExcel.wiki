The UDF functions in this repository for WEEKDAY, NETWORKDAYS, and WORKDAY were implemented to use a Snowflake table to acquire the Holidays that are skipped. This article describes how to install the HOLDIAYS Table:

1. Download from the [Samples Folder HOLIDAYS table](https://github.com/DataToolsPro/SnowUDFExcel/tree/main/samples/HOLIDAYS_TABLE)
2. In snowflake select the Table and Schema you want to add the holiday table. This should be the same schema where you are importing the UDF
3. Execute the TABLE CREATION and INSERT SQL to place holidays into the table.

The holidays data is available in a CSV format in the event you would like to add more holidays into your table.

The holidays included with this code come from the Federal Reserve bank website:
https://www.frbservices.org/about/holiday-schedules

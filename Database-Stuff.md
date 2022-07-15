# Sync Dev Database to Prod
1. Open up [MySql Workbench](https://dev.mysql.com/downloads/workbench/) and login
1. On the **Administration** tab on the left select **Data Export**.
1. Select the MLR database
1. Under **Export Options** select **"Export to Self-Contained File"**
1. Click **Start Export**
1. Once export is complete select **Data Import/Restore** from the **Administration** tab
1. At the top under **Import Options** select "**Import from Self-contained File**" and select the previous exported file
1. Below under "Default Schema to be Imported To" select the **MLR-Dev Database**
1. Press the **Start Import** button
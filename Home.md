Welcome to the com.castsoftware.uc.analytics.aar_engine wiki!

# 1. Description
AAR solution is built upon Apache Drill and is fundamentally a query engine that supports a variety of NoSQL databases and file systems, including HBase, MongoDB, Amazon S3, Azure Blob Storage, Google Cloud Storage, Swift, NAS and local files. A single query can join data from multiple data stores. For example, you can join CAST Rest API JSON response, to text file output to a psql query to a Central Schema to a user profile collection in MongoDB.
Leveraging Drill JSON data model AAR support queries on complex/nested data as well as rapidly evolving structures. AAR/Drill provides intuitive extensions to SQL so that you can easily query complex data.
AAR supports:
A. Self-service raw data exploration: You can explore and analyze CAST raw data sets of any complexity as they are produced, using familiar BI tools. You can now use SQL to natively query and manipulate complex/semi-structured CAST Rest API JSON data. Blend Rest API query with traditional CAST storage and dashboard services SQL query to gain new insights and more effectively determine what is useful and what is not, without spending lots of IT cycle.
B. Business intelligence on CAST analytics:  Specialized ANSI SQL extensions allow for instant flattening and native querying of even the most complex nested data. You can perform secure, concurrent, low latency SQL analytics your IT data. You can do instant joins across CAST and your own data to create blended data report and dashboard that highlight correlation and interdependency between CAST analytics and your own business and operational metrics.

# Release History
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 3.0.0 | Marco Marciano | Initial Version |
| 6.4.0 | Yun Liu | Second Version |
| 6.4.1 | Yun Liu | Updated for Datapond compatibility | 
| 6.5.0 | Yun Liu | Updated for field consistency and latest version of DataPond compatibility | 
| 6.5.1 | Yun Liu | Bug fix | 

# 2. Compatilibility
## 2.1. CAST AIP Compatibility
The following gives the list of CAST AIP configurations where the Extension has been implemented:

CAST AIP Release: 8.1.0 or better preferred

## 2.2. Other Technology Compatibility
MS PowerShell" version="0.0"
Apache Drill" version="1.12"
Oracle JDK 7 (or newer) installed (not JRE) in your environment variable as JAVA_HOME

# 3. Installation Instructions
3.1. Start Drill using below command: Navigate to AAR_INSTALL_v6.5.1\apache-drill-1.12.0\bin
sqlline -u "jdbc:drill:zk=local"

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.analytics.aar_engine/master/sqlline1.png)

3.2. Edit AAR_Installation_Pkg_v6.5.1\config.bat accordingly

![](https://github.com/CAST-Extend/com.castsoftware.uc.analytics.aar_engine/blob/master/config.PNG)

3.3. Run AAR_Installation_Pkg_v6.5.1\setup.bat

3.4. Verify if AAR is available at the designated folder

3.5. Install MapRDrillODBC.msi. Depending on the system type and reporting tool, pick the version accordingly. For example, if Excel is 32bit, and the system is 64bit, both 32bit and 64bit MapR ODBC Drivers will need to be installed.

3.6. Most views have been updated automatically (check Inputs folder). Views that start with "CUSTOM" need to be modified to reflect your portfolio data. For example, if you want to extract a list of action plans and exclusions, do the following:

##### 3.6.1 Edit AAR\Automation\Get_CSS_Batch\app_prefix.txt, replace 'webgoat' with list of schema prefix (without "_central")
##### 3.6.2 Run get_action_plans.bat and/or get_exclusions.bat (do the same for dlm, lego reports if needed)
##### 3.6.3 Run AAR\Automation\runCSSquery.bat
##### 3.6.4 Check if AAR\Inputs has CSS_action_plans.sql.psv and/or CSS_exclusions.sql.psv.

Welcome to the com.castsoftware.uc.analytics.aar_engine wiki!

# Description
AAR solution is built upon Apache Drill and is fundamentally a query engine that supports a variety of NoSQL databases and file systems, including HBase, MongoDB, Amazon S3, Azure Blob Storage, Google Cloud Storage, Swift, NAS and local files. A single query can join data from multiple data stores. For example, you can join CAST Rest API JSON response, to text file output to a psql query to a Central Schema to a user profile collection in MongoDB.
Leveraging Drill JSON data model AAR support queries on complex/nested data as well as rapidly evolving structures. AAR/Drill provides intuitive extensions to SQL so that you can easily query complex data.
AAR supports:
A. Self-service raw data exploration: You can explore and analyze CAST raw data sets of any complexity as they are produced, using familiar BI tools. You can now use SQL to natively query and manipulate complex/semi-structured CAST Rest API JSON data. Blend Rest API query with traditional CAST storage and dashboard services SQL query to gain new insights and more effectively determine what is useful and what is not, without spending lots of IT cycle.
B. Business intelligence on CAST analytics:  Specialized ANSI SQL extensions allow for instant flattening and native querying of even the most complex nested data. You can perform secure, concurrent, low latency SQL analytics your IT data. You can do instant joins across CAST and your own data to create blended data report and dashboard that highlight correlation and interdependency between CAST analytics and your own business and operational metrics.


## 1.1 Release History
6.4.0

# Compatilibility
## CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented:
CAST AIP Release: 7.3.6 or better
CAST AIP Release: 8.1.0 or better preferred

## Other Technology Compatibility
MS PowerShell" version="0.0"
Apache Drill" version="1.12"
Oracle JDK 7

# Installation Instructions
1. Unzip AAR_INSTALL_v6.4.zip
2. Edit AAR_Installation_Pkg_v6.4\config.bat according
3. Start Drill
4. Run setup_.bat
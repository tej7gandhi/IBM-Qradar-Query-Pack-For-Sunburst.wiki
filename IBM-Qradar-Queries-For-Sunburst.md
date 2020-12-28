Welcome to the IBM-Qradar-Query-Pack-For-Sunburst wiki!

Reference link for detailed procedure on finding Sunburst:

https://community.ibm.com/community/user/security/blogs/gladys-koskas1/2020/12/18/sunburst-indicator-detection-in-qradar

Here are few queries that you can execute in IBM Qradar to find IOC from the environment on Sunburst:

AQL queries:

**Identify beaconing from the ip address of Sunburst**

SELECT sourceip, destinationip,
UNIQUECOUNT(DATEFORMAT(starttime,'HH')) as 'different hours',
COUNT(*) as 'total flows'
FROM flows
WHERE flowdirection = 'L2R'
GROUP BY sourceip, destinationip
HAVING "different hours" > 20
AND "total flows" < 25
AND (destinationip='13.59.205.66' OR destinationip='54.193.127.66')
OR destinationip='54.215.192.52' OR destinationip='34.203.203.23' OR destinationip='139.99.115.204' OR destinationip='5.252.177.25'
OR destinationip='5.252.177.21' OR destinationip='204.188.205.176' OR destinationip='51.89.125.18' OR destinationip='167.114.213.199')


**Search for IP address for C2:**

Navigate to Search-->New Search-->Search Parameter-->Source or Destination IP equals any of  :
[13.59.205.66 or 54.193.127.66 or 54.215.192.52 or 34.203.203.23 or 139.99.115.204 or 5.252.177.25 or 5.252.177.21 or 204.188.205.176 or 51.89.125.18 or 167.114.213.199]

**Search for domain name:**

Navigate to Search-->Quick Filter:

avsvmcloud.com OR digitalcollege.org OR freescanonline.com OR deftsecurity.com	OR thedoccloud.com OR websitetheme.com	 OR highdatabase.com OR incomeupdate.com OR databasegalore.com OR panhardware.com OR zupertech.com OR seobundlekit.com OR lcomputers.com OR virtualdataserver.com OR webcodez.com OR infinitysoftwares.com OR ervsystem.com





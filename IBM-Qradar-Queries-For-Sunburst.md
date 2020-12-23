Welcome to the IBM-Qradar-Query-Pack-For-Sunburst wiki!

Here are few queries that you can execute in IBM Qradar to find IOC from the environment on Sunburst:

AQL queries:

**Queries to find out any of the ip address are connecting to ip address belonging to C2 servers of Sunburst malware.**

SELECT * FROM flows 
WHERE INCIDR('20.140.0.0/15',destinationip) OR (INCIDR('96.31.172.0/24 ',destinationip))
OR INCIDR('131.228.12.0/22 ',destinationip) OR INCIDR('144.86.226.0/24',destinationip
) OR INCIDR('144.86.226.0/24',destnationip) OR INCIDR('0.0.0.0/8',destinationip) OR INCIDR('172.16.0.0/12 ',destnationip)

SELECT * FROM events
WHERE INCIDR('20.140.0.0/15',destinationip) OR INCIDR('96.31.172.0/24 ',destinationip)
OR INCIDR('131.228.12.0/22 ',destinationip) OR INCIDR('144.86.226.0/24',destinationip
) OR INCIDR('144.86.226.0/24',destnationip) OR INCIDR('0.0.0.0/8',destinationip) OR INCIDR('172.16.0.0/12 ',destnationip)


**Identify beaconing from the ip address of Sunburst**

SELECT sourceip, destinationip,
UNIQUECOUNT(DATEFORMAT(starttime,'HH')) as 'different hours',
COUNT(*) as 'total flows'
FROM flows
WHERE flowdirection = 'L2R'
GROUP BY sourceip, destinationip
HAVING "different hours" > 20
AND "total flows" < 25
AND (INCIDR('20.140.0.0/15',destinationip) OR INCIDR('96.31.172.0/24 ',destinationip)
OR INCIDR('131.228.12.0/22 ',destinationip) OR INCIDR('144.86.226.0/24',destinationip
) OR INCIDR('144.86.226.0/24',destnationip) OR INCIDR('0.0.0.0/8',destinationip) OR INCIDR('172.16.0.0/12 ',destnationip))

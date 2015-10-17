# Get the IP address with the most requests 
`select remoteAddr,`
`count(*) as count, `
`(sum(elapsedTime) *1.66667e-5) as elapsed_sum`
`from requests_table`
`where methodName = 'GET'`
`group by remoteAddr`
`order by count DESC;`

# Show elapsed time and request count from specific IP
Create and fill calendar table to join with requests

`DROP PROCEDURE IF EXISTS FillCalendar;`

`DROP TABLE IF EXISTS calendar;`

`CREATE TABLE IF NOT EXISTS calendar(calendar_date DATE NOT NULL PRIMARY KEY, INDEX(calendar_date));`

`DELIMITER $$`
    `CREATE PROCEDURE FillCalendar(start_date DATE, end_date DATE)`
    `BEGIN`
    `DECLARE crt_date DATE;`
    `SET crt_date = start_date;`
    `WHILE crt_date <= end_date DO`
        `INSERT IGNORE INTO calendar VALUES(crt_date);`
        `SET crt_date = ADDDATE(crt_date, INTERVAL 1 DAY);`
    `END WHILE;`
    `END$$`
`DELIMITER ;`

`CALL FillCalendar('2013-10-01', '2015-10-31');`

Create temporary table to hold the results. Joining the  requests_table and calendar takes for ever.


`DROP TABLE IF EXISTS requests_table_tmp;`

`CREATE TEMPORARY TABLE IF NOT EXISTS requests_table_tmp (`
 `uid SERIAL PRIMARY KEY,`
 `req_count INT,`
 `elapsed_sum DOUBLE,`
 `req_date TIMESTAMP , INDEX(req_date)`
`) ENGINE=InnoDB;`

Run the query and insert it to the requests_table_tmp.

`TRUNCATE TABLE requests_table_tmp;`

`insert into requests_table_tmp (req_count,elapsed_sum,req_date)`
`select `
`count(*) as req_num, `
`(sum(elapsedTime) *1.66667e-5) as elapsed_sum, `
`timeStamp as req_date`
`from requests_table`
`where methodName = 'GET'`
`and userName != 'tester'`
`and remoteAddr ='192.168.100.1'`
`GROUP BY YEAR(timeStamp), MONTH(timeStamp), DAY(timeStamp);`


Now do the join.

`SELECT calendar_date, req_count, elapsed_sum`
`from calendar c `
    `left join requests_table_tmp pi on `
        `date(c.calendar_date) = date(pi.req_date)`
`GROUP BY date(c.calendar_date);`


# Parse logs with logstash
If you want to parse logs created by LOBCDER for logstash and store them in elasticsearch you can use the configuration file in https://github.com/skoulouzis/lobcder/blob/dev/lobcder-tests/etc/logstash-lobcder1.2.2.conf. 
You will need to edit the configuration file and set the paths that correspond to your setup.

#Query Elasocsearch
To export usage data to csv use these commands.
Usage on uploads:
`for((i=0;i<=2000000;i+=1000)); do curl "localhost:9200/_all/_search?q=rx_size:*&from=$i&size=1000" | jq --raw-output '.hits.hits | .[] | ._source | "\(.logdate)\t\(.rx_source)\t\(.rx_destination)\t\(.rx_speed)\t\(.rx_size)\t\(.rx_sourceLoc.country_code2)\t\(.rx_sourceLoc.country_name)"'; done  >> rx_size.csv`

or for specific dates. For example all of October : 

`for((i=0;i<=2000000;i+=1000)); do curl "localhost:9200/logstash-2013.10.*/_search?q=rx_size:*&from=$i&size=1000" | jq --raw-output '.hits.hits | .[] | ._source | "\(.logdate)\t\(.rx_source)\t\(.rx_destination)\t\(.rx_speed)\t\(.rx_size)\t\(.rx_sourceLoc.country_code2)\t\(.rx_sourceLoc.country_name)"'; done  >> rx_size.csv`
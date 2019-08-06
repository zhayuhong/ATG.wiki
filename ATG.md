
***

Table of contents
=================

<!--ts-->
   * **Post Related**
      * [View Tickets With Different Severity](#view-tickets-with-different-severity)
      * [Extract Tickets Information Based On Input File](#extract-tickets-information-based-on-input-file)
      * [View All Ticket Records](#view-all-ticket-records)
<!--te-->

# View Tickets With Different Severity
### Get the total ticket with high severity in all time.
send a GET request to /ticket/high, expect the server returns following in JSON: 
```
{
    "error": "Success",
    "post": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "High": "20%"
        }
    ]
}
```  
The server will return the distribution of tickets severity within 30 days. 

### Get the total ticket with minimal severity in all time.
send a GET request to /ticket/minimal, expect the server returns following in JSON: 
```
{
    "error": "Success",
    "post": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "Team": "team a",
            "Minium": "50%
        }
    ]
}
```  
The server will return the distribution of tickets severity within 30 days. 

### Get the total ticket with low severity in all time.
send a GET request to /ticket/severity/:appname, expect the server returns following in JSON: 
```
{
    "error": "Success",
    "post": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "App": "app 1",
            "Low": "30%",
        }
    ]
}
```  
The server will return the distribution of tickets severity within 30 days. 



#  Extract Tickets Information Based On Input File
send a GET request to /upload, expect the following: 
```
{
    "error": "Success",
    "post": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "file_name": "file.csv",
            "tickets_summary": summary_contents
        }
    ]
}
```
The server will return the distribution of tickets update status within 30 days. 

#  Save Input File
send a GET request to /save, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "file_name": "public/file.csv"
        }
    ]
}
```

#  View All Ticket Records
send a GET request to /save, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "result": data
        }
    ]
}
```
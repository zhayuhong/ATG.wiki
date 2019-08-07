
***

Table of contents
=================

1. [[View Tickets With Different Severity|Backend API#view-tickets-with-different-severity]]
2. [[Extract Tickets Information Based On Input File|Backend API#extract-tickets-information-based-on-input-file]]
3. [[View All Ticket Records|Backend API#view-all-ticket-records]]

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
            "tickets_summary": [
                {
                    "team_name": "Highmark Team1",
                    "ticket_name": "Ticket_1",
                    "file_name": "public/file.csv"
                    "submission_date": "2019-06-04T20:11:04.799Z"
                },
                {
                    "team_name": "Highmark Team2",
                    "ticket_name": "Ticket_2",
                    "file_name": "public/file.csv"
                    "submission_date": "2019-06-04T20:11:04.799Z"
                }
            ]
        }
    ]
}
```
The server will return the distribution of tickets update status within 30 days. 

#  Save Input File
send a GET request to /save with two files (PDF and CSV), expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "csv_name": "public/file.csv",
            "pdf_name": "public/file.pdf"
        }
    ]
}
```

#  View All Ticket Records
send a GET request to /search, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "Begin_time": "2019-05-04T20:11:04.799Z",     // in UTC
            "End_time": "2019-06-04T20:11:04.799Z",     // in UTC
            "result": [
                {
                    "IssueType": "Bug",
                    "Vulnerability_ID": "VULNERABILITY_1056079737",
                    "Vulnerability_URL": "https: / /tenv7.bluecrossmnonline.com /find -a -doctor /landing /"
                    "Summary": "Missing X -XSS -Protection Header",
                    "Description": "The application server does not set the ''X -XSS -Protection'' header in HTTP responses.",
                    "Severity": "Minimal",
                    "Impact": "Not Applicable",
                    "Recommendation": "The application or the web server should set the X -XSS -Protection header to reduce the likelihood of successful reflected cross -site scripting attacks."
                }
            ]
        }
    ]
}
```
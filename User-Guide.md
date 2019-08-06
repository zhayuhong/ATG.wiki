# Contents
1. [[Product Description|User Guide#product-description]]
2. [[Architecture Design|User Guide#architecture-design]]
3. [[Installing ATG|User Guide#installing-atg]]
4. [[Start ATG|User Guide#start-atg]]
5. [[Upload File Page|User Guide#upload-file-page]]
6. [[Confirmations Page|User Guide#confirmations-page]]
7. [[History Page|User Guide#History-page]]
8. [[Useful things to know|User Guide#useful-things]]

# <a name='product-description'>Product Description</a>
### Automatic Ticket Generating Platform
This platform is an automation that takes .csv and .pdf format of Cigital(Synopsis) reports and automate ticket generation in Highmark tracking platform, reduce manual work.
### Task View
Previously, ticket manager has to manually extract all information from Synopsis report and enter all information into Highmark tracking platform. This is a very tedious and time wasting process. Our platform will automate the ticket generating process and ticket manager only need to monitor the process, thus earning him more time to focus on tracking unsolved security issues. The stakeholders in this platform will be ticket manager and software team using and maintaining the HM ticket tracking server

# <a name='architecture-design'>Architecture Design</a>
### Layer Design
This is the layer design for our platform 1. A web interface is implemented using React and node.js. They are being chosen because they are powerful front end tools that is able to produce sophisticated front end functions and designs. Web interface will communicate with service layer functions for history management and information extraction using express.js framework. We uses express.js framework because it is good at handling different forms of data transfer. Finally, the ticket information are transfered in and out of the database by data access layer. We chose Mysql database to store the ticket information.
### Technic Summary
1. Node.js, React for frontend implementation
2. Express.js framework to handle data transfer
3. Mysql Database for data storage


# <a name='installing-atg'>Installing ATG</a>
Download code from Github [here](https://github.com/). 


# <a name='start-atg'>Start ATG</a>
Go to the folder ATG and type the following to start the frontend
```
npm start
```
Then go to the folder ATG/backend and type the following to start the backend
```
node index.js
```

# <a name='upload-file-page'>Upload File Page</a>
This pages allows you to upload the file and enter the required information for ticket generation.

User are required to enter these two fields:
1. Team Assign To: The Team Name that the Synopsis report is assigned to
2. Application Name: the Application Name that the Synopsis report is related to

User are required to also upload these two files:
1. Report: A .csv version of Synopsis report
2. PDF Report: A .pdf version of Synopsis report

All fields and files are required. If any of them is left empty, the platform will pop up a error message.


# <a name='confirmations-page'>Confirmations Page</a>

# <a name='History-page'>History Page</a>

# <a name='useful-things'>Useful things to know</a>

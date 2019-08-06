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
###  Platform
This platform is an automation that takes .csv and .pdf format of Cigital(Synopsis) reports and automate ticket generation in Highmark tracking platform, reduce manual work.
### Task View
Previously, ticket manager has to manually extract all information from Synopsis report and enter all information into Highmark tracking platform. This is a very tedious and time wasting process. Our platform will automate the ticket generating process and ticket manager only need to monitor the process, thus earning him more time to focus on tracking unsolved security issues. The stakeholders in this platform will be ticket manager and software team using and maintaining the HM ticket tracking server

<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/Task.png" width="500">

# <a name='architecture-design'>Architecture Design</a>
### Layer Design
This is the layer design for our platform 1. A web interface is implemented using React and node.js. They are being chosen because they are powerful front end tools that is able to produce sophisticated front end functions and designs. Web interface will communicate with service layer functions for history management and information extraction using express.js framework. We uses express.js framework because it is good at handling different forms of data transfer. Finally, the ticket information are transfered in and out of the database by data access layer. We chose Mysql database to store the ticket information.
This is the layer design for our platform 1. A web interface is implemented using React and node.js. They are being chosen because they are powerful front end tools that is able to produce sophisticated front end functions and designs. Web interface will communicate with service layer functions for history management and information extraction using express.js framework. We uses express.js framework because it is good at handling different forms of data transfer. Finally, the ticket information are transferred in and out of the database by data access layer. We chose Mysql database to store the ticket information.
<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/Layer.png" width="500">

### Technic Summary
1. Node.js, React for frontend implementation
2. Express.js framework to handle data transfer
@@ -28,17 +31,24 @@ Download code from Github [here](https://github.com/).


# <a name='start-atg'>Start ATG</a>
Go to the folder ATG and type the following to start the frontend
Go to the folder ATG and type the following to start the frontend.
```
npm start
```
Runs the app in the development mode.
Open http://localhost:3000 to view it in the browser.

The page will reload if you make edits.
You will also see any lint errors in the console.

Then go to the folder ATG/backend and type the following to start the backend
```
node index.js
```

# <a name='upload-file-page'>Upload File Page</a>
This pages allows you to upload the file and enter the required information for ticket generation.
<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/Upload.png" width="660">

User are required to enter these two fields:
1. Team Assign To: The Team Name that the Synopsis report is assigned to
@@ -53,16 +63,22 @@ All fields and files are required. If any of them is left empty, the platform wi

# <a name='confirmations-page'>Confirmations Page</a>
This pages shows you the extracted ticket information from .csv Synopsis report. Each ticket is given a Ticket ID in the format of 'vln-Application_name-01' etc. Then it asks user to enter the PDF page associated with each ticket.
<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/Comfirmation.png" width="660">

User are required to enter the following information:
1. PDF pages: enter the PDF pages that contains information about each ticket.

All inputs are required. If any of them is left empty, the platform will pop up a error message and prevent next action.
All inputs are required. If all inputs are entered, it will pop up a success window.
<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/Com_Link_His.png" width="660">

If any of them is left empty, the platform will pop up an error message and prevent next action.


# <a name='History-page'>History Page</a>
This pages shows you all tickets created.

<img src="https://github.com/zhayuhong/ATG/blob/master/public/UserGuidePics/History.png" width="660">

Each tickets are identified with the following information:
1. Ticket ID: Ticket ID of the ticket
2. Team Name: Name of the team that was assigned to this ticket
@@ -77,6 +93,6 @@ Each tickets are identified with the following information:


# <a name='useful-things'>Useful things to know</a>
Backend APIs are avialable for ticket information extraction and PDF seperation. Please refer to [[Backend API|Backend API]] for usage of APIs
Backend APIs are available for ticket information extraction and PDF separation. Please refer to [[Backend API|Backend API]] for usage of APIs


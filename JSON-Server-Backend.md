[JSON-Server](https://github.com/typicode/json-server) is used as Restful Backend for our application.
* Data is stored in json file. There are 2 files:  
        - db-sample.json: Containing sample data for entities. This file is checked to GIT. **Please update this file for entity schema changes**.  
        - db-local.json: Containing data of entities for your testing. This file is not checked to GIT.  
* Start the server: 
       - `npm run start:backend`: Start backend at port 3000 with db-local.json data.  
       - `npm run start:backend:sample`: Start backend at port 3000 with db-sample.json data.   

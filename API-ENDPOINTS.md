HUMAN RESOURCE MICROSERVICE ENDPOINTS:

**### **# EMPLOYEE APIs****

### 1. To add an employee: 
POST- http://localhost:8088/hr/employees
payload to add employee without supervisor details: 
   

    {
        "name": "harinder",
        "dob": "2018-11-11",
        "address": "saint marc",
        "status": true,
        "role": "dev",
        "salary": 123456,
        "leaves": {
            "leavesAllowed": 5
        }
    }

payload to an add employee with supervisor details:
    
    {
        "name": "abc",
        "dob": "2012-11-11",
        "address": "saint marc",
        "salary": 12345,
        "status": true,
        "role": "dev",
        "leaves": {
            "leavesAllowed": 5
        },
        "supervisor":{
           "empId": 1
        }
    }

### 2. To get the list of the employees:
GET:  http://localhost:8088/hr/employees

### 3. To get unique employee:
GET:  http://localhost:8088/hr/employees/{id}
Eg:  http://localhost:8088/hr/employees/1

### 4. To update some specific employee: 
PUT:  http://localhost:8088/hr/employees/{id}
Payload:


    {
         "empId": 1,
         "name": "harinder",
         "dob": "2018-11-11",
         "address": "saint marc",
         "salary": 12345,
         "status": true,
         "role": "dev",
         "supervisor":{
               "empId": 1
       	 }
    }

### 5.  To get the immediate subordinate employees under a supervisor employee
GET: http://localhost:8088/hr/employees/{id}/subordinates


### 6. To get immediate supervisor of an employee:
GET: http://localhost:8088/hr/employees/{id}/supervisor



**### **# LEAVE APIs:****

### 1. To get leaves of an employee
GET: http://localhost:8088/hr/employees/leaves?empid={id}
Eg: http://localhost:8088/hr/employees/leaves?empid=1

### 2. To update the leave object (leaves taken or leaves allowed):
PUT: http://localhost:8088/hr/employees/leaves/update-leave/{leaveid}
PAYLOAD: 


    {
    "leaveId": 2,
    "leavesAllowed": 5,
    "leavesTaken": 2
    }

### 3. To increment the leaves taken by an employee: 
PUT:http://localhost:8088/hr/employees/leaves/increment-leave?empid={id}&numofleaves={leavenumber}

### 4. To get the list of employees who have overused their leaves (leaves taken > leaves allowed)
GET: http://localhost:8088/hr/employees/leaves/employee-overused-leaves

**# **# RATING APIs:****

### 1. To get all the rating or feedback of an employee: 
GET: http://localhost:8088/hr/rating?empid={id}
     
### 2. To add or update the rating/feedback of an employee:
PUT: http://localhost:8088/hr/rating?ratedby={empId}&ratedfor={empId}
Payload:


    {
    "typeOfRating": "RATING", // RATING OR FEEDBACK
    "ratingStarCount": 1,
    "ratingDescription": "hey"
    }

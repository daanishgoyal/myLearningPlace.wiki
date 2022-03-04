BackEnd Documentation


# Table Of Contents
1. [API Documentation](https://github.com/daanishgoyal/myLearningPlace/wiki/BackEnd-Documentation#api-documentation)
  

# API Documentation

<details>
    <summary> Get Comments</summary>
    <p><br>
        This API is used to send the comments for a particular teacher when we display the individual teacher page.
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/getComments
   
<h3>Request Method   </h3>
    
    Get
  
<h3>Response    </h3>
    
    {"data": result}
  
</details>

<details>
    <summary> Get Locations</summary>
    <p><br>
        This API is used to send the Locations of all the present teachers in the database.  
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/getLocations
   
<h3>Request Method   </h3>
    
    Get
  
<h3>Response    </h3>
    
    {"data": result}
  
</details>

<details>
    <summary> Get Misc Images</summary>
    <p><br>
        This API is used to send the Images of all the present teachers in the database so that they can be displayed alongside the other information. 
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/getMiscImages
   
<h3>Request Method   </h3>
    
    Get
  
<h3>Response    </h3>
    
    {"data": result}
  
</details>

<details>
    <summary> Get Skills</summary>
    <p><br>
        This API is used to send the list of all Skills that are taught by the teachers. 
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/getSkills
   
<h3>Request Method   </h3>
    
    Get
  
<h3>Response    </h3>
    
    {"data": result}
  
</details>


<details>
    <summary> Greetings </summary>
    <p><br>
        This API is used check if the Back-End Server is up successfully and running.
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/
   
<h3>Request Method  </h3>
    Get
  
<h3> Response </h3>
    
    {"body": Hello, World!}
  
</details>


<details>
    <summary> Register </summary>
    <p> <br>
        This API is used to register a new learner in the database. This API contains four parameters:
        <ol>
           <li> First Name
           <li> Last Name
           <li> Email Address
           <li> Password
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080 +/api/register

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "firstName" : "user_1",
    "lastName" : "surname_1",
    "email" : "email_1000@gmail.com",
    "password" : "password_1000"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| FirstName  | The first name of the user  | string | |
| LastName  | The last name of the user  | string | | 
| Email Address  | The email address of the user  | string | Email address should be unique |
| Password | The first name of the user  | string | Password is encrypted and then stored |
  
<h3> Response Example</h3>

```json
{
    "data": {
        "ID": 7,
        "FirstName": "user_1",
        "LastName": "surname_1",
        "Email": "email_1000@gmail.com",
        "Password": "JDJhJDEyJDJkL2lzRzBxVXYza2dXeE9mQ0tzU3VwREZDTjk5bHhmRDRIdjZ0bG1HeWgvMElwOWM5bm0y"
    },
    "error": null,
    "rows_affected": 1
}
```     

<h3> Respone Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| data | Consists the data entries generated in the database along with a unique ID | json | |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| Rows Affected | the number of rows affected while insertion  | int | | 
</details>


















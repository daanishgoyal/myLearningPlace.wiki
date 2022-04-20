BackEnd Documentation


# Table Of Contents
1. [API Documentation](https://github.com/daanishgoyal/myLearningPlace/wiki/BackEnd-Documentation#api-documentation)
  

# API Documentation

<details>
    <summary>  Greetings  </summary>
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
    <summary>  Register  </summary>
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

<h3> Response Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| data | Consists the data entries generated in the database along with a unique ID | json | |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| Rows Affected | the number of rows affected while insertion  | int | | 
</details>



<details>
    <summary> Login </summary>
    <p> <br>
        This API is used to login a learner that has previously registered in the database. This API accepts two parameters:
        <ol>
           <li> Email Address
           <li> Password
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080 +/api/login

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "email" : "email_1000@gmail.com",
    "password" : "password_1000"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| Email Address  | The email address of the user  | string |
| Password | The first name of the user  | string | 
  
<h3> Response Examples </h3>
<h4> Case #1 - User Validated Successfully </h4>

> ```json
> {
>     "data": {
>         "ID": 7,
>         "FirstName": "user_1",
>         "LastName": "surname_1",
>         "Email": "email_1000@gmail.com",
>         "Password": "JDJhJDEyJDJkL2lzRzBxVXYza2dXeE9mQ0tzU3VwREZDTjk5bHhmRDRIdjZ0bG1HeWgvMElwOWM5bm0y"
>     },
>     "error": null,
>     "message": "User Validated",
>     "status": 200
> }
> ```     

<h4> Case #2 - Email Address not found </h4>

> ```json
> {
>     "message": "Email address not found",
>     "error": "Not Found",
>     "status": 404
> }
> ``` 

<h4> Case #3 - Invalid Password </h4>

> ```json
> {
>     "message": "Incorrect password, user is unauthorized",
>     "error": "Unauthorized",
>     "status": 401
> }
> ``` 

<h3> Response Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| data | Consists the data entries retrieved from the database | json | If the status is 200 |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| message | Returns an error message/ status message | string | Null, if no error is raised | 
| status | Status Code  | int | 200/401/404 | 
</details>


<details>
    <summary> Search  </summary>
    <p> <br>
        This API is used to search teacher based on a city or a skill or both city and skill This API accepts one\two parameters:
        <ol>
           <li> City
           <li> Skill
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080 +/api/search

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "skill" : "Yoga",
    "city" : "Orlando"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| Skill | The name of the skill | string |
| City | City name  | string | 
  
<h3> Response Examples </h3>
<h4> Case #1 - Search by location </h4>
<p> This case searches teacher in a given city </p>

**Request body**

> ```json
> {
>     "city" : "Miami",
>     "skill" : ""
> }
> ```

**Response body**
> ```json
> {
>     "data": [
>         {
>             "ID": 1,
>             "Name": "Bertie Yates",
>             "Age": 29,
>             "Profession": "Engineer",
>             "Experience": 5,
>             "Fees": 12,
>             "City": "Tampa",
>             "Description": "I am a certified yoga trainer. YTT 200 certified from Yoga alliance international",
>             "Subject": "Yoga - beginner to intermediate",
>             "Education": "MS in physics (Aug, 2016–Jul, 2021) from University of Port Harcourt, Nigeria",
>             "IsTeachesOnline": true,
>             "IsTeachesOffline": false,
>             "Rating": 7,
>             "CanCommute": false,
>             "Bio": "Namaste, My name is Bertie Yates and I am a yoga teacher. I have studied physics from University of Port Harcourt, Nigeria but my passion for yoga led me to become a yoga teacher and I have been teaching yoga for over two years now",
>             "ImagePath": "img/teacher/Teacher_1.jpg"
>         },
>         {
>             "ID": 2,
>             "Name": "Hester Hogan",
>             "Age": 32,
>             "Profession": "Freelancer",
>             "Experience": 3.5,
>             "Fees": 13,
>             "City": "Orlando",
>             "Description": "I am a certified yoga trainer. YTT 200 certified from Yoga alliance international",
>             "Subject": "Yoga - beginner to intermediate",
>             "Education": "MS in physics (Aug, 2016–Jul, 2021) from University of Port Harcourt, Nigeria",
>             "IsTeachesOnline": false,
>             "IsTeachesOffline": true,
>             "Rating": 8,
>             "CanCommute": false,
>             "Bio": "Namaste, My name is Hester Hogan and I am a yoga teacher. I have studied physics from University of Port Harcourt, Nigeria but my passion for yoga led me to become a yoga teacher and I have been teaching yoga for over two years now",
>             "ImagePath": "img/teacher/Teacher_2.jpg"
>         }
>     ],
>     "error": null,
>     "rows_affected": 2
> }
> ```     

<h4> Case #2 - Search by skill </h4>
<p> This case searches teacher by skill </p>

**Request body**

> ```json
> {
>     "city" : "",
>     "skill" : "Chess"
> }
> ```

**Response body**

> ```json
> {
>     "data": [
>         {
>             "ID": 6,
>             "Name": "John Matthews",
>             "Age": 50,
>             "Profession": "Master",
>             "Experience": 10,
>             "Fees": 23.5,
>             "City": "Miami",
>             "Description": "I am a certified yoga trainer. YTT 200 certified from Yoga alliance international",
>             "Subject": "Yoga - beginner to intermediate",
>             "Education": "MS in physics (Aug, 2016–Jul, 2021) from University",
>             "IsTeachesOnline": false,
>             "IsTeachesOffline": true,
>             "Rating": 10,
>             "CanCommute": false,
>             "Bio": "Namaste, My name is John Matthews and I am a yoga teacher. I have studied physics from University of Port Harcourt, Nigeria but my passion for yoga led me to become a yoga teacher and I have been teaching yoga for over two years now",
>             "ImagePath": "img/teacher/Teacher_6.jpg"
>         },
>         {
>             "ID": 13,
>             "Name": "John Matthews",
>             "Age": 50,
>             "Profession": "Master",
>             "Experience": 10,
>             "Fees": 23.5,
>             "City": "Miami",
>             "Description": "I am a certified yoga trainer. YTT 200 certified from Yoga alliance international",
>             "Subject": "Yoga - beginner to intermediate",
>             "Education": "MS in physics (Aug, 2016–Jul, 2021) from University",
>             "IsTeachesOnline": false,
>             "IsTeachesOffline": true,
>             "Rating": 10,
>             "CanCommute": false,
>             "Bio": "Namaste, My name is John Matthews and I am a yoga teacher. I have studied physics from University of Port Harcourt, Nigeria but my passion for yoga led me to become a yoga teacher and I have been teaching yoga for over two years now",
>             "ImagePath": "img/teacher/Teacher_6.jpg"
>         }
>     ],
>     "error": null,
>     "rows_affected": 2
> }
> ``` 

<h4> Case #3 - Search by skill and city </h4>
<p> This case searches teacher by skill in a given city</p>

**Request body**

> ```json
> {
>     "city" : "Miami",
>     "skill" : "Chess"
> }
> ```

**Response body**

> ```json
> {
>     "data": [
>         {
>             "ID": 6,
>             "Name": "John Matthews",
>             "Age": 50,
>             "Profession": "Master",
>             "Experience": 10,
>             "Fees": 23.5,
>             "City": "Miami",
>             "Description": "I am a certified yoga trainer. YTT 200 certified from Yoga alliance international",
>             "Subject": "Yoga - beginner to intermediate",
>             "Education": "MS in physics (Aug, 2016–Jul, 2021) from University",
>             "IsTeachesOnline": false,
>             "IsTeachesOffline": true,
>             "Rating": 10,
>             "CanCommute": false,
>             "Bio": "Namaste, My name is John Matthews and I am a yoga teacher. I have studied physics from University of Port Harcourt, Nigeria but my passion for yoga led me to become a yoga teacher and I have been teaching yoga for over two years now",
>             "ImagePath": "img/teacher/Teacher_6.jpg"
>         }
>     ],
>     "error": null,
>     "rows_affected": 1
> }
> ```
 
<h3> Response Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- |
| data | Consists the teacher data retrieved from the database | json |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| rows_affected | The number of teachers matching the search condition | |
</details>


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
    <summary>  createBooking  </summary>
    <p><br>
        This API is used to create/register a new booking appointment
    </p>
    
<h3>Target URL </h3>
   
    localhost:8080 +/api/booking/create

   
<h3>Request Method   </h3>
    
    Post
  

<h3> Request Header </h3>

```json
{
    "userId" : "3",
    "teacherId" : "2",
    "skillId" : "4",
    "slotId" : "2"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| userId | The Id of the user  | string |
| teacherId | The Id of the teacher| string | 
| skillId | The Id of the skill | string |
| slotId | The Id of the slot | string |

  
<h3> Response Examples </h3>
<h4> Case #1 - Booking Created Successfully </h4>

> ```json
> {
>     "confirmation_sent": true,
>     "data": {
>         "BookingId": 16,
>         "UserId": 4,
>         "TeacherId": 1,
>         "SkillId": 5,
>         "SlotId": 1,
>         "UserName": "Tester_Bob Bobby",
>         "UserEmail": "testuser.mylearningplace@gmail.com",
>         "TeacherName": "Bertie Yates",
>         "SkillName": "Zumba",
>         "SlotStartTime": "10:00 AM",
>         "SlotEndTime": "11:00 AM",
>         "SlotDay": "Sunday",
>         "SlotDate": "2022-04-17",
>         "UserFirstName": "Tester_Bob",
>         "BookingMessage": "Cleaning is a must"
>     },
>     "error_booking": null,
>     "error_confirmation": null,
>     "rows_affected": 1,
>     "status": 200
> }
> ```

<h4> Case #2 - Booking Failed due to Invalid data in the request payload </h4>

> ```json
> {
>     "message": "Data Validation failed. Booking failed.",
>     "error": "Not Acceptable",
>     "status": 406
> }
> ``` 


<h3> Response Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| confirmation_sent | If the confirmation email was sent | bool | null, if no error is raised | 
| data | Consists of the data entries created in the database | json | If the status is 200 |
| error_booking | Returns if any error caused while registering for a booking | error | Null, if no error is raised | 
| error_confirmation | Returns if any error caused while sending the confirmation email | error | Null, if no error is raised | 
| message | Returns an error message/ status message | string | Null, if no error is raised | 
| status | Status Code  | int | 200/406 | 
</details>



<details>
    <summary>  SearchBookingbyUserId  </summary>
    <p><br>
        This API is used to search the booking appointments booked under by a user
    </p>
    
<h3>Target URL </h3>
   
    localhost:8080 +/api/booking/search/userid

   
<h3>Request Method   </h3>
    
    Post
  

<h3> Request Header </h3>

```json
{
    "userId" : "1",
    "includePast" : "true"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| userId | The Id of the user for which we aim to find the booking  | string |
| includePast | if set to false, the search would show only upcoming bookings and discard the past bookings | string - boolean | 

  
<h3> Response Examples </h3>
<h4> Case #1 - `includePast = False` </h4>

> ```json
> {
>     "data": [
>         {
>             "UserName": "ABC DEF",
>             "TeacherName": "Bertie Yates",
>             "SkillName": "Basketball",
>             "SlotStartTime": "3:00 PM",
>             "SlotEndTime": "4:00 PM",
>             "SlotDay": "Tuesday",
>             "SlotDate": "2022-03-26"
>         },
>         {
>             "UserName": "ABC DEF",
>             "TeacherName": "Hester Hogan",
>             "SkillName": "Music",
>             "SlotStartTime": "5:30 PM",
>             "SlotEndTime": "6:30 PM",
>             "SlotDay": "Friday",
>             "SlotDate": "2022-03-26"
>         }
>     ],
>     "error": null,
>     "includePast": false,
>     "rows_affected": 2,
>     "status": 200
> }
> ```     

<h4> Case #2 - `includePast = True` </h4>

> ```json
> {
>     "data": [
>         {
>             "UserName": "ABC DEF",
>             "TeacherName": "Bertie Yates",
>             "SkillName": "Basketball",
>             "SlotStartTime": "3:00 PM",
>             "SlotEndTime": "4:00 PM",
>             "SlotDay": "Tuesday",
>             "SlotDate": "2022-03-26"
>         },
>         {
>             "UserName": "ABC DEF",
>             "TeacherName": "Hester Hogan",
>             "SkillName": "Music",
>             "SlotStartTime": "5:30 PM",
>             "SlotEndTime": "6:30 PM",
>             "SlotDay": "Friday",
>             "SlotDate": "2022-03-26"
>         },
>         {
>             "UserName": "ABC DEF",
>             "TeacherName": "Larry Little",
>             "SkillName": "Yoga",
>             "SlotStartTime": "10:00 AM",
>             "SlotEndTime": "11:00 AM",
>             "SlotDay": "Sunday",
>             "SlotDate": "2021-12-01"
>         }
>     ],
>     "error": null,
>     "includePast": true,
>     "rows_affected": 3,
>     "status": 200
> }
> ``` 


<h3> Response Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| data | Consists of the data entries created in the database | json | If the status is 200 |
| includePast | Consists of the boolean value sent in the request | boolean | |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| rows_affected | Returns the number of bookings found | int | | 
| status | Status Code | int | 200/404 | 
</details>

<details>
    <summary> Get Teacher Schedule </summary>
    <p><br>
        This API is used to send the list of all available booking slots that are available for every teacher. 
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/getTeacherSchedule
   
<h3>Request Method   </h3>
    
    POST
  
<h3>Request Header </h3>
    
    {"teacher": 1}
       
<h3> Request Fields </h3>
    
| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| teacher_id | The id of the teacher | int |

<h3> Response Examples </h3>


**Response body**

> ```json
> {
>     "data" : [
>        {
>            "SlotID" : 1
>	     "Day" : "Monday"
>	     "StartTime" : "5:00PM"
>            "EndTime" : "5:30PM"
>	     "Date" : 23/12/2022
>        }
>    ]
>     "error": null,
>     "rows_affected": 2
> }
> ```
</details>

<details>
    <summary> Cancel Booking </summary>
    <p><br>
        This API is used to cancel a booking/appointment made by the user with the respective teacher.
    </p>
    
<h3>Target URL </h3>
    
    localhost:8080 +/api/cancelbooking
   
<h3>Request Method   </h3>
    
    POST
  
<h3>Request Header </h3>
    
    {"bookingID": 1}
       
<h3> Request Fields </h3>
    
| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| bookingID | The id of the booking made | int |

<h3> Response Examples </h3>


**Response body**

> ```json
> {
>     "data" : booking cancelled
>     "status": 200
> }
> ```
</details>







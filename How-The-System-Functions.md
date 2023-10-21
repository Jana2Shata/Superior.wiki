> [Back to **Contents** page](Contents-at-a-Glance)

For a better, in-depth understanding of the system, this page provides information about some of the underlying details about the system.

## 1- Access Specifications:
The **Superior Unit** system has two types of users: **Supervisors** and **Students**. Each one has specific access to certain services. These specifications are explained below:

<div align= "center">

| Service | Supervisors | Students |
| :-- | :--: | :--: |
| Logging into the system | :heavy_check_mark: | :heavy_check_mark: |
| Communicating by Chat | :heavy_check_mark: | :heavy_check_mark: |
| Managing personal pages | :heavy_check_mark: | :heavy_check_mark: |
| Viewing personal acount information | :heavy_check_mark: | :heavy_check_mark: |
| Viewing students' informations | :heavy_check_mark: | |
| Working with students' lists  | :heavy_check_mark: | |
| Creating forms | :heavy_check_mark: | |
| Posting Advertisements | :heavy_check_mark: | |
| Launching and managing meetings | :heavy_check_mark: | |
| Managing and editing other students' personal pages | :heavy_check_mark: | |
| Requesting providing courses | | :heavy_check_mark: |
| Registring in forms | | :heavy_check_mark: |

</div>

## 2- Process functions:

The graphs below explain the steps the system follows when recieving requests of access from users: 

1. ### Loging into the system:

<div align= "center">
<img src ="https://github.com/Jana2Shata/Superior/blob/main/function%20login.png" width = "700">
</div>

<br>

**The first step of using the Superior system is to _log in_**. It is done according to the following process:
1. Users are asked to enter their username and password. Then, 
2. The system search in the database, this step has two possible outcomes: 
   1. If the entered information are stored in the database as an *active account*, then the system **accepts** the login requests and enables the user to view their account. 
   3. Else, if the entered information does not exist in the database, or stored as an *invalid account*, then the system **rejects** the login request.

<br>

2. ### Working with students' lists:
<div align= "center">
<img src ="https://github.com/Jana2Shata/Superior/blob/main/function%20list.png" width = "700">
</div>

<br>

**_Students Lists_ is a service that enables supervisors to arrange the groups of students under their supervision**. But because it includes access to students information, the system must manage this process carefully, to prevent any leaking of information. This process follows these steps:
1. When the supervisor enters the **Students Lists** page, the system recieves a request of access.
2. The system checks the supervisor's information. If the supervisor is stored in the database, then the system **accepts** the request.
3. The system retrieves the records of students the supervisor is responsible on from the database.
4. These records are displayed to the supervisor on the screen, and the supervisor is able to create and manage his/her lists.

---
#### [Back to the Contents page](Contents-at-a-Glance)
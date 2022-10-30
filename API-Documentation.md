# API Documentation

## Signup (Register)

#### Request Type: 
**POST** request

#### Deployed address:
http://ec2-44-202-130-117.compute-1.amazonaws.com/user/signup

#### Required Fields: 
* username (at least 5 characters)
* password (at least 8 characters,contains at least one upper case, one lower case letter, one digit)
* email address (should contain '@' sign and finish with ".com")
These fields should be added into **request BODY** in **JSON** format

#### Response Status Codes and Messages

* When at least one of the three required fields (username, password, email address) is missing
    * **Status Code:** 400 Bad Request 
    * **Message:** missing fields

* When the password is shorter than 8 characters
    * **Status Code:** 400 Bad Request 
    * **Message:** password is too short

* When a user having the same email address is already present
    * **Status Code:** 400 Bad Request 
    * **Message:** user with this email already exists

#### Example Request-Responses
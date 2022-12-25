# API Documentation

## Signup (Register)

#### Request Type: 
**POST** request

#### Response Status Code:
201 Created (when success) or 400 Bad Request ( [see this part](https://github.com/bounswe/bounswe2022group9/wiki/API-Documentation#response-status-codes-and-messages) of the page )
#### Deployed address:
http://ec2-44-202-130-117.compute-1.amazonaws.com/user/signup

#### Required Fields: 
* username (at least 5 characters)
* password (at least 8 characters,contains at least one upper case, one lower case letter, one digit)
* email (should contain '@' sign and finish with ".com")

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
* When username is shorter than 5 characters
    * **Status Code:** 400 Bad Request 
    * **Message:** username can't be shorter than 5 characters
* When password is shorter than 8 characters
    * **Status Code:** 400 Bad Request 
    * **Message:** password can't be shorter than 8 characters
* When password doesn't contain at least one upper case, one lower case letter and one digit
    * **Status Code:** 400 Bad Request 
    * **Message:** says what is missing in password
* When email format is invalid (i.e., doesn't and with .com or doesn't contain @ sign)
    * **Status Code:** 400 Bad Request 
    * **Message:** email is invalid
* Else (success case)
    * **Status Code:** 201 Created 
#### Example Request
##### With POSTMAN
![download](https://www.linkpicture.com/q/request-response.png)
##### With CURL
> curl --location --request POST 'http://ec2-44-202-130-117.compute-1.amazonaws.com/user/signup' \
> 
> --header 'Content-Type: text/plain' \
> 
> --data-raw '{
> 
>     "username" : "burakferit",
> 
>     "password": "12345678aA",
> 
>     "email": "aktan.burak@hotmail.com"
> 
> }'

***

## Login

#### Request Type: 
POST request

#### Response Status Code:
200 OK with access token (when success) or 400 Bad Request
#### Deployed address:
http://ec2-44-202-130-117.compute-1.amazonaws.com/user/login

#### Required Fields: 
* username
* password

These fields should be added into request BODY in JSON format

#### Response Status Codes and Messages

* When at least one of the required fields (username or password) is missing
    * Status Code: 400 Bad Request 
    * Message: username or password is missing

* When the username does not exist
    * Status Code: 400 Bad Request 
    * Message: no user found with this username

* When password is wrong
    * Status Code: 400 Bad Request 
    * Message: wrong password

* Else (success case)
    * Status Code: 200 OK
    * Response: access token in JSON format


#### Example Request
##### With POSTMAN
![download](https://www.linkpicture.com/q/Screen-Shot-2022-10-31-at-19.47.00.png)
##### With CURL
curl --location --request POST 'http://ec2-44-202-130-117.compute-1.amazonaws.com/user/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username" : "omersismann",
    "password": "Password123!"
}'
Image

# Update Profile Info

#### Request Type
POST request

#### Response Status Code:
200 OK (when success) or 400 Bad Request

#### Deployed address:
http://ec2-44-202-130-117.compute-1.amazonaws.com/api/v1/update_profile_info

#### Required Fields: 
* email
* birthdate
* location
* name

#### Response Status Codes and Messages

* When at least one of the four required fields (name, birthdate, location, email address) is missing
    * **Status Code:** 400 Bad Request 
    * **Message:** missing fields

* A user with given ID (given as path variable)
    * **Status Code:** 400 Bad Request 
    * **Message:** user with given id doesn't exist
* Else (success case)
    * **Status Code:** 200 OK
#### Example Request

##### With CURL
curl --location --request POST 'http://127.0.0.1/api/v1/users/1/update-profile-info' \
--header 'Content-Type: application/json' \
--header 'Cookie: csrftoken=oghkEx99VD87EOnBho9a3yPRt5tnsxFPVPePYFQklqR7aVy50TVQm06z0J969XIa' \
--data-raw '{
    "username" : "burakferit",
    "password": "12345678aA",
    "birthdate": "2001-06-06",
    "location" : "istanbul",
    "name":"burak ferit aktan",
    "email":"aktan.burak@hotmail.com"
}'

##### With POSTMAN
![update_profile_info](https://user-images.githubusercontent.com/61063293/203059368-c376ba15-d05b-478f-b3d2-2f2c2720cd4d.png)


# Unfollow

#### Request Type
POST request

#### Response Status Code:
200 OK (when success) or 400 Bad Request

#### Required Fields:
* token (as header)
* followed_id (in the request body)

#### Response Status Codes and Messages

* When at least one of the two required fields (token, followed_user_id) is missing
    * **Status Code:** 400 Bad Request 
    * **Message:** missing fields

* Users don't exist
    * **Status Code:** 400 Bad Request 
    * **Message:** no user found with this token

* There is no following relationship between users
    * **Status Code:** 400 Bad Request 
    * **Message:** follower not exist
* Else (success case)
    * **Status Code:** 200 OK
#### Example Request

##### With CURL
curl --location --request POST 'http://127.0.0.1/api/v1/unfollow' \
--header 'Authorization: 123' \
--header 'Content-Type: text/plain' \
--header 'Cookie: csrftoken=oghkEx99VD87EOnBho9a3yPRt5tnsxFPVPePYFQklqR7aVy50TVQm06z0J969XIa' \
--data-raw '{
    '\''followed_id'\'' : '\''3'\''
}'



# Recommend Art Items

#### Request Type
GET request

#### Response Status Code:
200 OK (when success) or 400 Bad Request

#### Required Fields:
* followed_id (as a path variable)


Nothing is needed as header or in request body.

#### Relative Path
base address + "/api/v1/recommend/art-items/<user-id>"
#### Response Status Codes and Messages

* There is no user with given ID
    * **Status Code:** 400 Bad Request 
    * **Message:** no user found with given id

* Else (success case)
    * **Status Code:** 200 OK
    * **Returned:** Recommendations coming to the user in JSON format
#### Example Request

##### With CURL
> curl --location --request GET 'http://127.0.0.1/api/v1/recommend/art-items/3' \
> --header 'Cookie: csrftoken=oghkEx99VD87EOnBho9a3yPRt5tnsxFPVPePYFQklqR7aVy50TVQm06z0J969XIa'

##### With POSTMAN
![image](https://user-images.githubusercontent.com/61063293/209465945-d5d32a51-f445-49c4-a343-625b11152390.png)



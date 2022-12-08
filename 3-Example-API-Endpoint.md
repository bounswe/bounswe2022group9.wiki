Link to the deployed API: `http://ec2-44-202-130-117.compute-1.amazonaws.com`

Here are 3 example core functionalities of our backend API. They are getting user by id, getting favourites of an art item and following a user. 

## 1. GET /api/v1/users/:id

This endpoint takes user id from request url and returns all needed information to be showed on the user's profile page. This endpoint is used when a user visits profile page of another user.

Request. 
`curl --location --request GET 'http://ec2-44-202-130-117.compute-1.amazonaws.com/api/v1/users/1' \
--header 'Authorization: c25a9acbd3d5f144268e6b081d603ac5884f678b9bc2f74b02ac494f73a03c5b' \
--data-raw ''`

Response. 
`{
  "id": 1,
  "username": "omersisman",
  "email": "omer@gmail.com",
  "birthdate": "1999-01-01",
  "name": "Omer Faruk Sisman",
  "art_items:": [
    {
      "id": 1,
      "owner_name": "Omer Faruk Sisman",
      "img_url": "some-image-url-here",
      "description": "my art item description",
      "date": "2022-01-01",
      "tags:": [
        null,
        null,
        null
      ],
      "comment_count": 2,
      "favourite_count": 0
    },
    {
      "id": 2,
      "owner_name": "Omer Faruk Sisman",
      "img_url": "some-image-url-here",
      "description": "my art item description",
      "date": "2022-01-01",
      "tags:": [
        null,
        null,
        null
      ],
      "comment_count": 0,
      "favourite_count": 1
    },
    {
      "id": 3,
      "owner_name": "Omer Faruk Sisman",
      "img_url": "some-image-url-here",
      "description": "my art item description",
      "date": "2022-01-01",
      "tags:": [
        null,
        null,
        null
      ],
      "comment_count": 1,
      "favourite_count": 0
    }
  ],
  "profile_img_url": "https://www.linkpicture.com/q/LPic6370e982af0ad569150138.png",
  "location": "Istanbul",
  "is_following": false
}`

## 2. GET /api/v1/art-items/:id/favourites

This endpoint takes art item id from request url and returns the information to be showed as a list of all the users who are favourited this art item.

Request
`curl --location --request GET 'http://ec2-44-202-130-117.compute-1.amazonaws.com/api/v1/art-items/1/favourites' \
--header 'Authorization: c25a9acbd3d5f144268e6b081d603ac5884f678b9bc2f74b02ac494f73a03c5b' \
--data-raw ''`

Response. 
`{
  "favourites": [
    {
      "id": 1,
      "username": "omersisman",
      "name": "Omer Faruk Sisman",
      "profile_img_url": "https://www.linkpicture.com/q/LPic6370e982af0ad569150138.png",
      "location": "Istanbul"
    }
  ]
}`

## 3. POST /api/v1/follow. 

This endpoint takes user id and date from request body and makes follower/following relations between the user who sent the request and the user who are followed.

Request
`curl --location --request POST 'http://ec2-44-202-130-117.compute-1.amazonaws.com/api/v1/follow' \
--header 'Authorization: c25a9acbd3d5f144268e6b081d603ac5884f678b9bc2f74b02ac494f73a03c5b' \
--data-raw '{
    "followed_user_id": 2,
    "date": "2022-11-11"
}'`

Response
`200 OK`
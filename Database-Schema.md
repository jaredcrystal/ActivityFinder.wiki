
## Database Schema: 
We use two database schemas. One to store users, and one to store activities.   

The user schema is as follows:   
         
{   
    "_id": "user@emal.com",   
    "activitiesLiked": ["Ice Skating"],   
    "__v": 0,   
    "admin": false,   
    "email": "user@emal.com",   
    "password_hash": "$2a$10$CZC0emirkw4.tCvJEfUGfuSb/ss20oqU5t4H/n7xeS4kbyCRPvOUS",   
    "username": "User"    
}   
           
We use the email as the unique ID, since all emails must be unique. This also allows easy lookup by email. We then store the activities that a user has liked by the titles of the activities, the hash of the password, and a user's display name.
   
The activity schema is as follows:   
{   
    "_id": "Ice Skating",   
    "title": "Ice Skating",   
    "description": "You all know what ice skating is.",   
    "price": "5",   
    "address": "seven peaks ice arena in provo",   
    "upvotes": "8",   
    "comments": [],   
    "tags": [
        "ice",
        "skating",
        "fun",
        "winter",
        "cold",
        "date",
        "christmas"
    ],   # 
    "__v": 0   
}

The id is stored as the title of the activity, to avoid duplicate activities. We then store all the information needed for displaying and searching through activities.

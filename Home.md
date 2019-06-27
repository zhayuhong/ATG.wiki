To make a GET/POST request, download [Postman](https://www.getpostman.com/) or use your favorite app. 

DEMO API at **http://soranoumi.org:7777/api/<parameter\>** (if the server is not up, send me a DM)  

color indicator: 
![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `UPDATED` ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Requires Token` ![#f1cf12](https://placehold.it/15/f1cf12/000000?text=+) `Only available on server` ![#55b437](https://placehold.it/15/55b437/000000?text=+) `Video Demo`

***

Table of contents
=================

<!--ts-->
   * **User Related**
      * [Account Registration](#account-registration)
      * [Account Login](#account-login)
      * [Getting User Profile](#getting-users-profile-as-a-guest)
      * [View Avatar](#view-user-avatar)
      * [Edit User Profile](#---edit-user-profile)
      * [Reset User's Password](#-reset-users-password)
   * **Post Related**
      * [Upload Post](#--upload-a-post)
      * [View Post](#view-a-post)
      * [View All Posts / Request From A User](#view-all-post-from-a-user)
      * [View All Posts / Request From One Category](#view-post--requests-by-categories)
      * [View All Posts / Request From One Category And By Tags](#view-post--requests-by-categories-and-tags)
      * [Edit Post](#-edit-post)
      * [View Picture In Post](#view-picture-in-post)
      * [Like a post](#-like-a-post)
      * [Dislike a post](#--dislike-a-post)
      * [Delete Post](#-delete-a-post)
      * [Publish Request](#-publish-request)
      * [Search Post / Request](#search-post--request)
      * [Save a draft](#---save-a-draft)
      * [Edit Draft](#--edit-draft)
      * [View all draft from a user](#----view-all-draft-from-a-user)
   * **Comment Related**
      * [Upload Comment](#--send-a-comment)
      * [View Comment](#--get-all-comment-of-a-post)
      * [View All of your own comment](#--view-all-of-your-comment)
   * **Chat Related**
      * [Get Conversation ID](#--start-a-chat-session-getting-the-conversation-id)
      * [Send A Message](#--send-a-message)
      * [Get Full Conversation](#--get-full-conversation)
      * [Get List of Conversation](#--get-list-of-conversation)
<!--te-->

# Account Registration:   
send a JSON object to /user through POST (http://soranoumi.org:7777/api/user)  

DEMO: 
```
{      
    "username": "test",  // REQUIRED. backend DO NOT check email format. 
    "password": "test",  // REQUIRED. 
    "nickname": "test"   // OPTIONAL. User can edit through edit profile API. 
}
```
if success, the following JSON will return: 
```
{
    "error": "Success", 
    "token": "a33289f"    //actual token is longer
}
```
if something wrong happens, then the following JSON will return, and the browser will pick up the error code automatically (see backend code) from the response. 
```
{
    "error": "This user already exist!"
}
```
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:  
[Normal Registration Process](http://soranoumi.org/movie/cs407/Registration.mp4)  
[Registration with nickname](http://soranoumi.org/movie/cs407/Registration_nickname.mp4)  
[Error checking: User already exist](http://soranoumi.org/movie/cs407/Registration_exist.mp4)  

# Account Login:   
send a JSON object to /login through POST  
DEMO: 
```
{
    "username": "test",
    "password": "test"
}
```
Upon successful login, The following will return. 
```
{
    "error": "Success",
    "token": "eycXPBrQE" \\actual token will be much longer. 
}
```
The **token** will be stored automatically to browser's localStorage. you can verify the token from console with `localStorage.getItem('token')`  
This token enable the webapp to remember the login status, as well as letting the backend figure out which user is sending a request. It is **very important** to keep this token. The lost or modify of the token will resulting the backend returns an error.   

If the login is not successful, then the returning JSON will contain the corresponding message (e.g. user not exist / incorrect password) just like above, and the browser will again pick up the error code automatically (try itself to see how it works :)).   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Login with error checking](http://soranoumi.org/movie/cs407/Login.mp4)    

# Getting user's profile as a guest
send a GET request to the following: /user/:username  

Example:   
send a GET request to http://soranoumi.org:7777/api/user/a    
the following will be returned
```
{
    "user": {
        "favorite": [
            {
                "tag": [
                    "computer,monitor"
                ],
                "time": "2018-03-06T17:31:47.661Z",
                "picture": [],
                "delete": false,
                "avaliability": true,
                "like": [],
                "dislike": [],
                "like_count": 0,
                "dislike_count": 0,
                "_id": "5a9ed083143ace053ccb928b",
                "uid": "5a8d356a8ea81320ef108109",
                "title": "test",
                "category": "sublease",
                "__v": 0
            },
            {
                "tag": [
                    "computer"
                ],
                "time": "2018-03-06T17:31:47.661Z",
                "picture": [],
                "delete": false,
                "avaliability": true,
                "like": [],
                "dislike": [],
                "like_count": 0,
                "dislike_count": 0,
                "_id": "5a9ed083143ace053ccb928b",
                "uid": "5a8d356a8ea81320ef108109",
                "title": "test",
                "category": "sublease",
                "__v": 0
            }
        ],
        "_id": "5a8d356a8ea81320ef108109",
        "username": "sora",
        "__v": 0,
        "avatar": "5a8d356a8ea81320ef108109.jpeg",
        "nickname": "sora"
    }
}
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Getting User Data (both with or without nickname scenarios)](http://soranoumi.org/movie/cs407/Getting_User_Profile.mp4)    

# View User avatar   
send a GET request to /user/:username/avatar, token is not required.   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View User Avatar](http://soranoumi.org/movie/cs407/User_Avatar.mp4)  

# ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)   Edit User Profile 
send a form object to /user through PUT WITH token, the form can include the following fields
```
    avatar: file      //optional
    nickname: text    //optional
    password: text    //optional
```
**IMPORTANT!!** Don't forget to include the token in the header, refer the token usage above. Otherwise I don't know which user's profile you are changing.   

If any field is left blank, then it is not going to be changed.   
Or on front-end, if any value is blank, just remove the corresponding key.   

Avatar accept JPG/JPEG/PNG/GIF with no size limit (yet).   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Edit User Profile With All Field](http://soranoumi.org/movie/cs407/Edit_user_all_field.mp4)    
[Edit User Profile With Some Field](http://soranoumi.org/movie/cs407/edit_user_profile_some_field.mp4)    
[Edit User Profile With Invalid Token / Not Logged In](http://soranoumi.org/movie/cs407/edit_user_profile_invalid_token.mp4)    
# ![#f1cf12](https://placehold.it/15/f1cf12/000000?text=+) Reset User's Password

send a form object to /iforgot through POST, the form can include the following fields: 
```
    email: text                             //required
```  

Expect the server returns the following in JSON:  
```
{  
    "error": "Success",
}  
```
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:  
[Reset Password Normal Sequence](http://soranoumi.org/movie/cs407/Forgot_Password_normal.mp4)    
[Error Checking](http://soranoumi.org/movie/cs407/Forgot_Password_error.mp4)


# ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)  Upload a post

send a form object to /post through POST, the form can include the following fields
```
    title: text                             //required
    category: text                          //required, must be either 'secondhand', 'sublease' or 'shareride'
    tag: text                               //optional
    type: text                              //optional, must be either 'post' or 'request'
    price: text (number, float is OK)       //optional
    content: text                           //optional
    picture: file                           //optional
    picture: file                           //send another picture, up to 9 files. 
```  
Expect the server returns the following in JSON:  
```
{  
    "error": "Success",
    "pid": "5a7b00a"     //actual PID is longer
}  
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Upload Post Containing All Field](http://soranoumi.org/movie/cs407/upload_post_full.mp4)    
[Upload Post Partial Field and Error Checking](http://soranoumi.org/movie/cs407/upload_post_error_case.mp4)        

# View a post  
send a GET request to /post/:pid, expect the server returns following in JSON: 
```
{
    "post": {
        "tag": [                                // if exist
            "anyTag"
        ],
        "time": "2018-03-04T20:11:04.799Z",     // in UTC
        "picture": [                            // if exist
            "BJ1J7RYdz.jpeg",
            "HyxymRtdz.jpeg"
        ],
        "avaliability": true,
        "like_count": 0,
        "dislike_count": 0,
        "like": [],
        "dislike": [],
        "uid": {
            "_id": "5a9c4ac932a29c0beb4a2096",
            "username": "usertest"
            "nickname": "some nickname",        // if exist
        },
        "title": "delete",
        "price": 10,                            // if exist
        "content": "delete test",               // if exist
        "category": "secondhand"
    }
}
```  

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View A Post](http://soranoumi.org/movie/cs407/view_post.mp4)           


#  View all post from a user  
send a GET request to /user/:username/posts, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "time": "2018-02-21T09:08:35.266Z",        // In UTC
            "picture": [],
            "_id": "5a8d3713cb53cc2229cab667",         //pid
            "title": "asdf",
            "category": "secondhand"
        }, 
        {
            "tag": [
                "anyTag"
            ],
            "time": "2018-03-04T20:11:04.799Z",
            "picture": [
                "BJ1J7RYdz.jpeg",
                "HyxymRtdz.jpeg"
            ],
            "avaliability": true,
            "like_count": 0,
            "dislike_count": 0,
            "like": [],
            "dislike": [],
            "_id": "5a9c52d89b233c0eb2c98f5f",
            "title": "test",
            "price": 10,
            "content": "test",
            "category": "secondhand"
        },
        {
             // more potential posts
        }
    ]
}
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View All Post From a User](http://soranoumi.org/movie/cs407/view_post_from_a_user.mp4)   
[View All Post From a User Error Checking](http://soranoumi.org/movie/cs407/view_post_from_a_user_error.mp4)         

#  View post / requests by categories  
send a GET request to /post/:category/:pagenumber  OR   
send a GET request to /request/:category/:pagenumber    
category **must be** one of the following: secondhand, sublease, shareride  
page number must be a integer  
expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "time": "2018-02-21T09:32:20.082Z",          // In UTC
            "picture": [],
            "_id": "5a8d3ca48ec93f257ec9790a",           //pid
            "uid": {
                "_id": "5a8d356a8ea81320ef108109",       //uid
                "username": "sora", 
                "nickname": "sora"
            },
            "title": "asdf",
            "category": "secondhand"
        }, 
        {
            "tag": [
                "anyTag"
            ],
            "time": "2018-03-04T20:11:04.799Z",
            "picture": [
                "BJ1J7RYdz.jpeg",
                "HyxymRtdz.jpeg"
            ],
            "avaliability": true,
            "like_count": 0,
            "dislike_count": 0,
            "like": [],
            "dislike": [],
            "_id": "5a9c52d89b233c0eb2c98f5f",
            "uid": {
                "_id": "5a9c4ac932a29c0beb4a2096",
                "username": "usertest"
            },
            "title": "test",
            "price": 10,
            "content": "test",
            "category": "secondhand"
        },
        {
             // more potential posts
        }
    ]
}
```
The server will return 30 items / page, descending by date. 

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View All Post By Categories](http://soranoumi.org/movie/cs407/view_post_by_tags.mp4)   
[View All Post By Categories Error Checking](http://soranoumi.org/movie/cs407/view_post_by_tags_error.mp4)         


#  View post / requests by categories and Tags   
send a GET request to /post/:category/:tag/:pagenumber  OR   
send a GET request to /request/:category/:tag/:pagenumber    
category **must be** one of the following: secondhand, sublease, shareride  


#  ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Edit Post  
Send a form using PUT request to /post/:pid, the form can include the following fields
```
    title: text                             //required
    category: text                          //required, must be either 'secondhand', 'sublease' or 'shareride'
    price: text (number, float is OK)       //optional
    content: text                           //optional
    availability: text                      //optional, must be either 'true' or 'false
    draft: false                            //required
```  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Edit Post's Scenario 1](http://soranoumi.org/movie/cs407/Edit_post.mp4)   
[Edit Post's Scenario 2](http://soranoumi.org/movie/cs407/Edit_post_partial.mp4)    
[Edit Post's Error Checking](http://soranoumi.org/movie/cs407/Edit_post_error.mp4)       

#  View picture in Post  
Send a GET request to /post/picture/:file  
Example: /post/picture/a.png

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View Picture In Post](http://soranoumi.org/movie/cs407/View_picture_in_post.mp4)  

#  ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Like a post  
Send a POST request to /post/:pid/like  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```  
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Like a Post](http://soranoumi.org/movie/cs407/Like_a_post.mp4)   
[Error Handling](http://soranoumi.org/movie/cs407/like_error_handling.mp4) 

#  ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)  Dislike a post  
Send a POST request to /post/:pid/dislike  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```  

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Dislike a Post](http://soranoumi.org/movie/cs407/Dislike_a_post.mp4)   
[Error Handling](http://soranoumi.org/movie/cs407/dislike_error_handling.mp4) 

#  ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Delete a post  
Send a DELETE request to /post/:pid  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```  
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Delete a Post](http://soranoumi.org/movie/cs407/delete_post.mp4)   
[Error Handling](http://soranoumi.org/movie/cs407/delete_post_error_handling.mp4) 

#  ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Publish request  
Exact same thing as [Upload post](#---upload-a-post), however send a POST request to /request  
For Edit request, Delete request, like / dislike request etc, use /post/* corresponding APIs

#  Search Post / Request    
Send a POST request to /search    
send a form object to /search through POST, the form can include the following fields  
```
    keyword: text                             //required
```    

Right now post / requests that exist and available will be returned based on how close the title matches the keyword.   
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)  Save a draft

send a form object to /post/draft through POST, the form can include the following fields
```
    title: text                             //required
    category: text                          //required, must be either 'secondhand', 'sublease' or 'shareride'
    tag: text                               //optional
    type: text                              //optional, must be either 'post' or 'request'
    price: text (number, float is OK)       //optional
    content: text                           //optional
    picture: file                           //optional
    picture: file                           //send another picture, up to 9 files. 
```  
Expect the server returns the following in JSON:  
```
{  
    "error": "Success",
    "pid": "5a7b00a"     //actual PID is longer
}  
```


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Edit Draft  
Send a form using PUT request to /post/:pid, the form can include the following fields
```
    title: text                             //required
    category: text                          //required, must be either 'secondhand', 'sublease' or 'shareride'
    price: text (number, float is OK)       //optional
    content: text                           //optional
    availability: text                      //optional, must be either 'true' or 'false
    draft: true                             //required
```  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)   View all draft from a user  
send a GET request to /user/:username/draft, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "time": "2018-02-21T09:08:35.266Z",        // In UTC
            "picture": [],
            "_id": "5a8d3713cb53cc2229cab667",         //pid
            "title": "asdf",
            "category": "secondhand"
        }, 
        {
            "tag": [
                "anyTag"
            ],
            "time": "2018-03-04T20:11:04.799Z",
            "picture": [
                "BJ1J7RYdz.jpeg",
                "HyxymRtdz.jpeg"
            ],
            "avaliability": true,
            "like_count": 0,
            "dislike_count": 0,
            "like": [],
            "dislike": [],
            "_id": "5a9c52d89b233c0eb2c98f5f",
            "title": "test",
            "price": 10,
            "content": "test",
            "category": "secondhand"
        },
        {
             // more potential posts
        }
    ]
}
```

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Send A Comment    
Send a form using POST request to /comment/:pid, the form can include the following fields   
```
    comment: text                             //required
    picture: file                             //optional
```  
when success, expect the following in JSON: 
```
{
    "error": "OK", 
    "commentID": "1234567"                           // Actural commentID is longer   
}
```

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)  Get All Comment of a post    
Send a GET request to /comment/:pid,   
when success, expect the following in JSON: 
```
{
    "error": "OK",
    "comments": [
        {
            "picture": [],
            "time": "2018-04-15T00:33:05.073Z",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "comment": "comment test"
        },
        {
            "picture": [],
            "time": "2018-04-15T00:31:03.942Z",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "comment": "comment test"
        },
        {
            "picture": [
                "HkCVgegnM.png"
            ],
            "time": "2018-04-14T21:18:48.341Z",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "comment": "comment test"
        }
    ]
}
```  

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) View All of your comment   
Send a GET request to /comment/list/comment WITH TOKEN, the form can include the following fields   

when success, expect the following in JSON: 
```
{
    "error": "OK",
    "comments": [
        {
            "picture": [
                "default.jpg"
            ],
            "time": "2018-04-14T21:15:40.762Z",
            "uid": "5acff90d2e582125bb58ed0c",
            "pid": {
                "_id": "5ad26f469e32e44f71da7bbf",
                "title": "comment_form_data"
            },
            "comment": "comment test"
        },
        {
            "picture": [
                "default.jpg"
            ],
            "time": "2018-04-14T21:16:46.926Z",
            "uid": "5acff90d2e582125bb58ed0c",
            "pid": {
                "_id": "5ad26f469e32e44f71da7bbf",
                "title": "comment_form_data"
            },
            "comment": "comment test"
        },
        {
            "picture": [],
            "time": "2018-04-14T21:16:57.673Z",
            "uid": "5acff90d2e582125bb58ed0c",
            "pid": {
                "_id": "5ad26f469e32e44f71da7bbf",
                "title": "comment_form_data"
            },
            "comment": "comment test"
        }
    ]
}
```
 
# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Start A Chat Session: Getting the Conversation ID    
Send a GET request WITH TOKEN to /chat/:username IN ORDER TO GET CONVERSATION ID, the form can include the following fields   

when success, expect the following in JSON: 
```
{
    "error": "OK",
    "cid": "5acff9852e582125bb58ed0e",
    "conversation": [                                 // Provided for Convience. 
        {
            "picture": [
                "Hy_i-WehG.png"
            ],
            "message": "form_data_test + pic",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "createdAt": "2018-04-14T22:33:09.638Z"
        },
        {
            "picture": [],
            "message": "8000",
            "uid": {
                "_id": "5acff9102e582125bb58ed0d",
                "username": "umi@soranoumi.org",
                "nickname": "umi"
            },
            "createdAt": "2018-04-13T00:31:42.613Z"
        },
        {
            "picture": [],
            "message": "How much is your house",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "createdAt": "2018-04-13T00:30:31.404Z"
        }
    ]
}
```

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Send A Message    
Send a form using POST request to /chat/:cid, cid is conversation ID, see the API above. the form can include the following fields   
```
    message: text                             //required
    picture: file                             //optional
```  
when success, expect the following in JSON: 
```
{
    "error": "OK", 
}
```

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Get Full Conversation    
Send a GET request to /chat/id/:cid WITH TOKEN, the form can include the following fields   

when success, expect the following in JSON: 
```
{
    "error": "OK",
    "conversation": [
        {
            "picture": [],
            "message": "form_data_test + pic",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "createdAt": "2018-04-15T00:39:32.068Z"
        },
        {
            "picture": [
                "Hy_i-WehG.png"
            ],
            "message": "form_data_test + pic",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org",
                "nickname": "sora"
            },
            "createdAt": "2018-04-14T22:33:09.638Z"
        },
    ]
}
```


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Get List of Conversation    
Send a GET request to /chat/list_conversation WITH TOKEN, the form can include the following fields   

when success, expect the following in JSON: 
```
{
    "error": "OK",
    "conversations": [
        {
            "startFlag": false,
            "picture": false,
            "conversationId": "5ad3b5f351aff673a3fc2365",
            "message": "8000",
            "uid": {
                "_id": "5acff90d2e582125bb58ed0c",
                "username": "sora@soranoumi.org"
            },
            "createdAt": "2018-04-15T20:31:02.255Z",
            "updatedAt": "2018-04-15T20:31:02.255Z"
        },
        {
            "startFlag": false,
            "picture": false,
            "conversationId": "5ad3b78d9c574874468d1cf0",
            "message": "form_data_test + pic=adf",
            "uid": {
                "_id": "5ad3b71c9c574874468d1cec",
                "username": "a@a.com"
            },
            "createdAt": "2018-04-15T20:55:45.275Z",
            "updatedAt": "2018-04-15T20:55:45.275Z"
        }
    ]
}
```
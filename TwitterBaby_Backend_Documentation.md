# **Basic Server Operation**
    q to shutdown server
    i to reconstruct database to default (w/ some initial collections)
    r to reconstruct testing database

# **package model**
    import "model"

### CONST
```go
UserCollection = "users"
CommentCollection = "comments"
TweetCollection = "tweets"
NotificationCollection = "notifications"
NewTweetType = "NewTweet"
FollowType = "Follow"
```

### TYPES

> Tweet : Data structure that holds a single tweet.
```go
type Tweet struct {
    ID          bson.ObjectId `json:"id" bson:"_id"`
    Owner       string        `json:"owner" bson:"owner"`
    From        string        `json:"from,omitempty" bson:"from,omitempty"`
    Message     string        `json:"message" bson:"message"`
    Numcomment  int           `json:"numcomment" bson:"numcomment"`
    Picture     string        `json:"picture" bson:"picture"`
    Timestamp   time.Time     `json:"timestamp,omitempty" bson:"timestamp"`
}
```

> User : Data structure that holds a single user.
```go
type User struct {
    ID        bson.ObjectId `json:"-" bson:"_id"`
    Username  string        `json:"username" bson:"username"`                       // unique
    FirstName string        `json:"firstname" bson:"firstname"`
    LastName  string        `json:"lastname,omitempty" bson:"lastname,omitempty"`
    Password  string        `json:"password,omitempty" bson:"password"`
    Email     string        `json:"email" bson:"email"`                             // unique
    Followers []string      `json:"followers,omitempty" bson:"followers,omitempty"`
    Following []string      `json:"following,omitempty" bson:"following,omitempty"`
    Bio       string        `json:"bio,omitempty" bson:"bio,omitempty"`
    Tag       string        `json:"tag,omitempty" bson:"tag,omitempty"`
    Picture   string        `json:"picture,omitempty" bson:"picture,omitempty"`
    Token     string        `json:"token,omitempty" bson:"-"`
}
```

> Comment : Data structure that holds a single comment.
```go
type Comment struct {
    ID              bson.ObjectId   `json:"id" bson:"_id"`
    FromTweetID     string          `json:"fromtweetid" bson:"fromtweetid"`
    FromUsername        string      `json:"fromusername,omitempty" bson:"fromusername,omitempty"`
    Message         string          `json:"message" bson:"message"`
    Timestamp   time.Time           `json:"timestamp,omitempty" bson:"timestamp"`
}
```

> Individual : Data structure that contains notifications for a single user.
```go
type Individual struct {
    ID              bson.ObjectId   `bson:"_id"`
    Username        string          `bson:"username"`
    Notifications   []Notification  `bson:"notifications"`
}
```

> Notification : Data structure that holds a notification.
```go
type Notification struct {
    Timestamp   time.Time   `bson:"timestamp"`
    Type        string      `bson:"type"`
    Detail      interface{} `bson:"detail"`
}
```

> NewTweetNotif : Data structure that holds a new tweet notification.
```go
type NewTweetNotif struct {
    Publisher   string      `bson:"publisher"`
}
```

> FollowNotif : Data structure that holds a follow notification.
```go
type FollowNotif struct {
    Followee    string      `bson:"followee"`
    Follower    string      `bson:"follower"`
}
```

# **package handler**
    import "handler"

### TYPES

> Handler : Handler for dealing with requests.
```go
type Handler struct {
    DB              *mgo.Session
    DBName          string
    UserHandler		*user.Handler
    TweetHandler	*tweet.Handler
    CommentHandler	*comment.Handler
    NotifHandler	*notification.Handler
}
```

# **package tweet**
    import "tweet"

### Functions

```go
func (h *Handler) DeleteTweet(c echo.Context) (err error)
```
> DeleteTweet : Delete a specific tweet.  
> URL: "/api/v1/deleteTweet/:tweet"  
> Method: DELETE  
> Return 204 No Content on success.  
> Return 400 Bad Request if∂ tweet ID is malformed.  
> Return 404 Not Found if the tweet is not in the database.  
> Sample call:  
> curl -X DELETE http://127.0.0.1:1323/api/v1/deleteTweet/59d24577311bc337bfec6d01 -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDcyMTE5MzIsImlkIjoiNTlkMjQ1NzczMTFiYzMzN2JmZWM2Y2Y5IiwidXNlcm5hbWUiOiJKYXNvbkhvIn0.30Q7qaaWDYysgU-AG5Ql9Q3iRD2ytKD89Z0B_3j46KQ'


```go
func (h *Handler) FetchTweets(c echo.Context) (err error)
```
> FetchTweets : FetchTweets : Handle requests asking for a list of tweets posted by a specific user.  
> URL: "/api/v1/tweetlist/:username"  
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X GET 'http://127.0.0.1:1323/api/v1/tweetlist/JasonHo?page=2&perpage=5' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDcyMTE5MzIsImlkIjoiNTlkMjQ1NzczMTFiYzMzN2JmZWM2Y2Y5IiwidXNlcm5hbWUiOiJKYXNvbkhvIn0.30Q7qaaWDYysgU-AG5Ql9Q3iRD2ytKD89Z0B_3j46KQ'

```go
func (h *Handler) FetchTweetTimeLine(c echo.Context) (err error)
```
> FetchTweets : FetchTweets : Handle requests asking for a list of tweets timeline from the following list of specific user.  
> URL: "/api/v1/tweettimeline/:username"  
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X GET 'http://127.0.0.1:1323/api/v1/tweettimeline/JasonHo?page=1&perpage=8' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDc2NTg3NzcsImlkIjoiNTlkMjQ1NzczMTFiYzMzN2JmZWM2Y2Y5IiwidXNlcm5hbWUiOiJKYXNvbkhvIn0.cxeHwH70xknAkfxX6G5YQtWbFvoB4bxVDRZRO0aJBIU'

```go
func (h *Handler) NewTweet(c echo.Context) (err error)
```
> NewTweet : Add one tweet for a specific user.  
> URL: "/api/v1/newTweet"  
> Method: POST  
> Return 201 Created on success, along with the tweet data.    
> Return 400 Bad Request if the content of the tweet is empty.  
> Return 400 Bad Request if the image is larger than 10 MB.
> Sample call:  
> curl -X POST http://127.0.0.1:1323/api/v1/newTweet -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MTAwNjMzOTksInVzZXJuYW1lIjoiSmFzb25IbyJ9.WyNqjjuWBGd4oeiM68l2mRqRMXO-asdb7by7b7imKdU' -d '{"message":"Test comment"}'

# **package user**
    import "user"

```go
func (h *Handler) FetchUserInfo(c echo.Context) (err error)
```
> FetchUserInfo : Return user info for a specific user, and whether it is followed by the current user.  
> \# Response does not include the full list of followers and following, only the counts.  
> URL: "/api/v1/userInfo/:username"  
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X GET http://localhost:1323/api/v1/userInfo/JasonHo -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00'

```go
func (h *Handler) Follow(c echo.Context) (err error)
```
> Follow : Add a specific username to the current user's following set, and add current user to that user's follower list.  
> URL: "/api/v1/follow/:username"  
> Method: POST  
> Return 200 OK on success, along with the user's following list.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/follow/JasonHo -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00'

```go
func (h *Handler) Unfollow(c echo.Context) (err error)
```
> Follow : Remove a specific username from the current user's following set, and remove current user from that user's follower list.  
> URL: "/api/v1/unfollow/:username"  
> Method: POST  
> Return 200 OK on success, along with the user's following list.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/unfollow/JasonHo -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00'

```go
func (h *Handler) Login(c echo.Context) (err error)
```
> Login : Login to an account associated with the email address and the password.  
> URL: "/api/v1/login"  
> Method: POST  
> Return 200 OK on success, along with the user data, which now contains a token.  
> Return 401 Unauthorized if an account associated with the email address and password is not found.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/login -H 'Content-Type: application/json' -d '{"email":"hojason117@gmail.com","password":"test1"}'

```go
func (h *Handler) ShowFollower(c echo.Context) (err error)
```
> ShowFollower : Return the follower list for a specific user, along with some followers info.  
> URL: "/api/v1/showFollower/:username"  
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X GET http://localhost:1323/api/v1/showFollower/TomRiddle -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00'

```go
func (h *Handler) ShowFollowing(c echo.Context) (err error)
```
> ShowFollowing : Return the following list for a specific user, along with some followings info.  
> URL: "/api/v1/showFollowing/:username"  
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X GET http://localhost:1323/api/v1/showFollowing/TomRiddle -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00'

```go
func (h *Handler) Signup(c echo.Context) (err error)
```
> Signup : Create an user instance.   
> URL: "/api/v1/signup"  
> Method: POST  
> Return 201 Created on success, along with the user data.  
> Return 400 Bad Request if one of username, firstname, email, password is empty, or username, email already used.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/signup -H 'Content-Type: application/json' -d '{"username":"eve","firstname":"Evelyn","password":"pass","email":"eve@gmail.com"}'

```go
func (h *Handler) UpdateUserInfo(c echo.Context) (err error)
```
> UpdateUserInfo : Update a user's info, only firstname, lastname, bio, and tag are allowed to be modified.  
> \# Request body must contain all four fields, even if they are empty or not modified.  
> URL: "/api/v1/updateUserInfo"  
> Method: POST  
> Return 200 OK on success, along with the user data.  
> Return 400 Bad Request if firstname is empty.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/updateUserInfo -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00' -d '{"firstname":"Jason","lastname":"Ho","bio":"","tag":""}'

```go
func (h *Handler) UpdateProfilePicture(c echo.Context) (err error)
```
> UpdateProfilePicture : Update a user's profile picture, or remove profile picture by sending an empty string.  
> \# Image is to be encoded into base 64 string, and cannot be larger than 10 MB.  
> URL: "/api/v1/updateProfilePic"  
> Method: POST  
> Return 201 Created on success, along with the user data.  
> Return 400 Bad Request if the image is larger than 10 MB.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -X POST http://localhost:1323/api/v1/updateProfilePic -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MDk2NDQ0MTYsInVzZXJuYW1lIjoiSmFzb25IbyJ9.6CuSl0_Y-e_M_70WXEGz5sl95QwUVIjeqQLImzds_00' -d '{"picture":"iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAAjVBMVEXp6en///+8vLwPZ66L1fPY"}'

# **package comment**
    import "comment"

```go
func (h *Handler) NewComment(c echo.Context) (err error)
```
> NewComment : Add one comment for a specific tweet.
> URL: "/api/v1/newcomment/:tweet"
> Method: POST
> Return 200 Created on success, along with the comment data.
> Return 404 Not Found if the tweetID is not in the database.
> Return 400 Bad Request if the content of the comment is empty.  
> Sample call:  
> curl -X POST http://127.0.0.1:1323/api/v1/newcomment/59fdd076311bc30ffb5592b1 -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MTAwNjMzOTksInVzZXJuYW1lIjoiSmFzb25IbyJ9.WyNqjjuWBGd4oeiM68l2mRqRMXO-asdb7by7b7imKdU' -d '{"message":"Are your kidding me?"}'

```go
func (h *Handler) FetchComment (c echo.Context) (err error)
```
> FetchComment : Handle requests asking for a list of comment depend on a specific tweet.
> URL: "/api/v1/fetchcomment/:tweet"
> Method: GET  
> Return 200 OK on success.  
> Return 404 Not Found if the tweetID is not in the database.
> Sample call:  
> curl -X GET http://127.0.0.1:1323/api/v1/fetchcomment/59fdd076311bc30ffb5592b1 -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MTAwNjMzOTksInVzZXJuYW1lIjoiSmFzb25IbyJ9.WyNqjjuWBGd4oeiM68l2mRqRMXO-asdb7by7b7imKdU'

# **package notification**
    import "notification"

### Functions

```go
func (h *Handler) GetConnection(c echo.Context) (err error)
```
> GetConnection : Upgrade a client connection to websocket.   
> URL: "/api/v1/ws/:username"  
> Method: GET  
> Return 201 Created on success, along with the user data.  
> Return 400 Bad Request if failed to make connection.  
> Return 404 Not Found if the user is not in the database.  
> Sample call:  
> curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Host: localhost:1323" -H "Origin: http://localhost:1323" -H "Sec-WebSocket-Key: SGVsbG8sIHdvcmxkIQ==" -H "Sec-WebSocket-Version: 13" http://localhost:1323/api/v1/ws/JasonHo

# **Notifications**

### On Connect
> After a websocket connection is established, the server will dump all unacked notifications to the browser, in timestamp ascending order(oldest first).  

### New Tweet
> Whenever there is a new tweet from any of the followees of the current user, the server will push a new tweet notification to the current user's browser.  
> Message type: Text  
> Sample message: "New tweets."  

### Follow
> Whenever a new follower follows the current user, the server will push a follow notification to the current user's browser, containing the timestamp and the follower.  
> Message type: JSON  
> Sample message: {"timestamp":"2017-11-04T18:13:03.902-04:00","type":"Follow","detail":"TomRiddle"}  

### Clear notifications
> If a client sends a clear notifications message to the server, the server will then remove all notifications from the unacked notification list.  
> Message type: Text  
> Sample message: "Clear notifications."  

# **Tips for Go**
* Don’t name a function starting with a capital letter if you don’t need to export it.
* Use godoc command to automatically generate documentation.

# **Tips for backend**
* [echo Twitter cookbook](https://github.com/labstack/echox/tree/master/cookbook/twitter)
* [Post v.s. Put](https://stackoverflow.com/questions/630453/put-vs-post-in-rest)
* [REST API Documentation](https://bocoup.com/blog/documenting-your-api)
* [QueryParam vs PathParam](https://stackoverflow.com/questions/11552248/when-to-use-queryparam-vs-pathparam)
* [path params vs. query params in a RESTful API](https://stackoverflow.com/questions/30967822/when-do-i-use-path-params-vs-query-params-in-a-restful-api)

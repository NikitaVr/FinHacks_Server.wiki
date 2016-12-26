Here is a description of how each endpoint on the server is expected to function.


### USER LOGIN
type: POST

URL: FILL THIS IN

request data 
```
 {

 username: "Joe",

 password: "bestpassword"

 }
```

response data 
```
{

successStatus: "True/False"

}
```
### Sign Up
type: POST

URL: FILL THIS IN

request data 
```
{

username: "Joe",

password: "bestpassword"

}
```
### GET BALANCE
type: POST

URL: FILL THIS IN

request data
```
{

username: "Joe"

}
```
response data 
```
{
amount: "25.00$"
}
```
### MAKE TRANSACTION
type: POST

URL: FILL THIS IN

request data
```
{

senderUserName: "Joe",

receiverUserName: "Bob",

amount: "12.00$"

}
```
response data
```
{

success: "True/False"

}
```
### GET KARMA
TYPE: POST

URL: FILL THIS IN

request data
```
{

username: "Joe"

}
```
response data
```
{

upVotes: "43",

downVotes: "5"

}
```

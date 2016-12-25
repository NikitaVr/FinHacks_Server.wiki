Here is a description of how each endpoint on the server is expected to function.


### USER LOGIN
type: POST

request data {

username: "Joe",

password: "bestpassword"

}

response data {

successStatus: "True/False"

}

### GET BALANCE
type: POST

request data{

username: "Joe"

}

response data {
amount: "25.00$"
}

### MAKE TRANSACTION
type: POST

request data

{

senderUserName: "Joe",

receiverUserName: "Bob",

amount: "12.00$"

}

response data

{

success: "True/False"

}
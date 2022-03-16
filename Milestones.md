# Auth

1. [Authentication Flow Basics - 1](https://medium.com/geekculture/13-steps-for-perfect-authentication-flow-in-backend-4fad7dce0e0)



### APIS 


###### Get OTP

GET - '/otp?phone_num=<PHONE_NUM>'

Response:
```
{
    success: true/false
}
```


###### Registration/Login API. 

POST - `/login`

Request: 
```
{
   phone_num: <PHONE_NUM>,
   otp: <OTP>
}
```       

Response:
```
{
    token: <TOKEN>   
}
```

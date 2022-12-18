# Project: Authia

## End-point: Request for signup with email
### Method: POST
>```
>{{url}}/verification/email/signup
>```
### Body (**raw**)

```json
{
    "email" : "example@gmail.com"
}
```

### Response: 200
```json
{
    "privateKey": "93106",
    "publicKey": "V0CxPON5Vd3E1kkQFXiGWN9i1bnTsCN3W1IgwTdNLZhbiowO86"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Request for signup with phone number
### Method: POST
>```
>{{url}}/verification/phone/signup
>```
### Body (**raw**)

```json
{
    "mobile" : "09155896347"
}
```

### Response: 200
```json
{
    "privateKey": "10306",
    "publicKey": "7UnqgggikrGonohjwPKcowu1ngSmj1juYwiOU7I2OLLdphdKrt"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Request for user recovery with phone number
### Method: POST
>```
>{{url}}/verification/phone/recovery
>```
### Body (**raw**)

```json
{
    "mobile" : "09125588999"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Request for user recovery with email
### Method: POST
>```
>{{url}}/verification/email/recovery
>```
### Body (**raw**)

```json
{
    "email" : "mivode6226@gruppies.com"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Request for changing email
### Method: POST
>```
>{{url}}/verification/email
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "email" : "mivode6226@gruppies.com"
}
```

### Response: 200
```json
{
    "privateKey": "09752",
    "publicKey": "bFa6TywbJHliYd3DNZcb7mrSy4i1wjbqXQ54mXPUd293h2u7Yl"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Request for changing phone number
### Method: POST
>```
>{{url}}/verification/phone
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "mobile" : "09125588999"
}
```

### Response: 200
```json
{
    "privateKey": "77655",
    "publicKey": "tC2qxDv8jejMNGKTd7AoRtxwRLn1ZQ3ZMjq7HxTRual2fLhfR8"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Signup with phone number
### Method: POST
>```
>{{url}}/phone/signup
>```
### Body (**raw**)

```json
{
    "name" : "Authia User",
    "password" : "123456789",    
    "privateKey": "10306",
    "publicKey": "7UnqgggikrGonohjwPKcowu1ngSmj1juYwiOU7I2OLLdphdKrt"
}
```

### Response: 201
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: User recovery with phone number
### Method: PUT
>```
>{{url}}/phone/recovery
>```
### Body (**raw**)

```json
{
    "password" : "12345678912",
    "privateKey": "7184",
    "publicKey": "dvPaBbrM5Sk0hiL1GQta2FaRnOv9xCH1L1sGkfqHBh21a9P2nH"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: User recovery with email
### Method: PUT
>```
>{{url}}/email/recovery
>```
### Body (**raw**)

```json
{
    "password" : "123456789123",
    "privateKey": "96077",
    "publicKey": "7h8zQSR0YQvzqBEHQQUpoNtqrHCwiXfajDQY9I9qS4p3teqhjS"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Signup with email
### Method: POST
>```
>{{url}}/email/signup
>```
### Body (**raw**)

```json
{
    "name" : "Authia User2",
    "password" : "123456789",
    "privateKey": "93106",
    "publicKey": "V0CxPON5Vd3E1kkQFXiGWN9i1bnTsCN3W1IgwTdNLZhbiowO86"
}
```

### Response: 201
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Signin with email
### Method: POST
>```
>{{url}}/email/signin
>```
### Body (**raw**)

```json
{
    "password" : "123456789",
    "email" : "mivode6226@gruppies.com"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Signin with phone number
### Method: POST
>```
>{{url}}/phone/signin
>```
### Body (**raw**)

```json
{
    "password" : "123456789123",
    "mobile" : "09125588999"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get user sessions list
### Method: GET
>```
>{{url}}/session
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Response: 200
```json
[
    {
        "_id": "639b63af85e6838f66a21de9",
        "platform": "unknown",
        "os": "unknown",
        "ip": "::1",
        "date": "2022-12-15T18:13:03.090Z"
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Remove session
### Method: DELETE
>```
>{{url}}/session/639b67e685e6838f66a21e08
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Edit name of user
### Method: PUT
>```
>{{url}}/user/name
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "name" : "Messi"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Edit email
After email is changed, user is signed out.
### Method: PUT
>```
>{{url}}/user/email
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "privateKey": "09752",
    "publicKey": "bFa6TywbJHliYd3DNZcb7mrSy4i1wjbqXQ54mXPUd293h2u7Yl"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Edit user phone number
After phone number is changed, user is signed out.
### Method: PUT
>```
>{{url}}/user/phone
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "privateKey": "77655",
    "publicKey": "tC2qxDv8jejMNGKTd7AoRtxwRLn1ZQ3ZMjq7HxTRual2fLhfR8"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Edit password of user
### Method: PUT
>```
>{{url}}/user/password
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Body (**raw**)

```json
{
    "password" : "123456798"
}
```

### Response: 200
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get user info
### Method: GET
>```
>{{url}}/user
>```
### Headers

|Content-Type|Value|
|---|---|
|xAuth|{{code}}|


### Response: 200
```json
{
    "name": "Authia User2",
    "email": "example@gmail.com"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
_________________________________________________
Powered By: [postman-to-markdown](https://github.com/bautistaj/postman-to-markdown/)
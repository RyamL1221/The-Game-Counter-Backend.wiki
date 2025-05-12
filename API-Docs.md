Welcome to the The Game Counter Backend wiki! We'll be using Python, Flask, and Numpy in order to set up our backend.

# Endpoints:

## /plus-one:

**METHOD**: POST

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"auth_token": "token",
"email": "email@email.com"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Invalid or Expired Auth Token | {'statusCode': 401, message: 'Invalid Auth Token'}
| Email doesn't exist in DB | {'statusCode': 404, message: 'Email not found'}              
| Added Plus One Successfully       | {'statusCode': 200, body: [user_data]}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

## /read:

**METHOD**: GET

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"auth_token": "token",
"email": "email@email.com"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Invalid or Expired Auth Token | {'statusCode': 401, message: 'Invalid Auth Token'}
| Email doesn't exist in DB | {'statusCode': 404, message: 'Email not found'}              
| Retrieved data successfully       | {'statusCode': 200, body: [user_data]}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

## /minus-one:

**METHOD**: POST

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"auth_token": "token",
"email": "email@email.com"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Invalid or Expired Auth Token | {'statusCode': 401, message: 'Invalid Auth Token'}
| Email doesn't exist in DB | {'statusCode': 404, message: 'Email not found'}              
| Subtracted One Successfully       | {'statusCode': 200, body: [user_data]}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

## /login:

**METHOD**: POST

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"email": "email@email.com",
"password": "password"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Invalid credentials | {'statusCode': 401, message: 'Invalid credentials'}
| Email doesn't exist in DB | {'statusCode': 404, message: 'Email not found'}              
| Login Successful      | {'statusCode': 200, token: token, message: 'Login successful'}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

## /register:

**METHOD**: POST

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"email": "email@email.com",
"password": "password",
"security_question": "question",
"security_answer": "answer"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Email already exists| {'statusCode': 409, message: 'Email already exists'}
| Register Successfully      | {'statusCode': 200, message: 'User registered successfully'}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

## /get-security-question:

**METHOD**: GET

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
"email": "email@email.com"
```

**Return:**

| Situation           | Return Value              
|---------------------|----------------------------|
| JSON body does not match schema | {'statusCode': 400, message: 'JSON body does not match schema'} 
| Email doesn't exist in DB | {'statusCode': 404, message: 'Email not found'}              
| Retrieved data successfully       | {'statusCode': 200, 'security_question': 'question'}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}
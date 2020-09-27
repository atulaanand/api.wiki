# Register

POST URL - /auth/register
<br>
PARAMS
<div>
{
  "name": "MASAI School",<br>
  "email": "hello@masai.com"<br>
  "password": "secret",<br>
  "username": "masai-school",<br>
  "mobile": "9876543210",<br>
  "description": "A Transformation in education!" <br>
}
<div>
RESPONSE
<div>
Success (Status Code - 200)
<div>
{
  "error": false,<br>
  "message": "Registration Success"<br>
}
<div>
Failure (Status Code - 200)
<div>
{
  "error": true,<br>
  "message": "Registration failed, user already exists"<br>
}
<div>
Login
<div>
POST URL - /auth/login
<div>
PARAMS
<div>
{
  "password": "secret",<br>
  "username": "masai-school"<br>
}
<div>
RESPONSE
<div>
Success (Status Code - 200)
<div>
{
  "error": false,<br>
  "token": "cc4a5ce1b3df48aec5d22d1f16b894a0b894eccc"<br>
}
<div>
Failure (Status Code - 401)
<div>
{
  "error": true,<br>
  "message": "Invalid login creadentials"<br>
}
<div>
Profile
<div>
GET URL - /user/<username><br>
Requried Headers - Authorization: Bearer <user token><br>
Success (Status Code - 200)
<div>
{
  "name": "MASAI School",<br>
  "email": "hello@masai.com",<br>
  "username": "masai-school",<br>
  "mobile": "9876543210",<br>
  "description": "A Transformation in education!" <br>
}
<p>
Error (Status Code - 401)
<div>
{
  "message" : "Invalid token for the user"<br>
}
## UserManagementAPI_msfsd HTTP webservice operation example

HTTP logging is shown in VS code terminal at bottom

**1. HTTP POST on login URL to retrieve token**

URL: http://localhost:5224/user/login

HTTP method: POST

![8](https://github.com/user-attachments/assets/5d3876f1-8c7f-4a40-a6c6-becfe72d7628)

**2. HTTP GET on initial database**

URL: http://localhost:5224/user/

HTTP method: GET

![1](https://github.com/user-attachments/assets/61f00865-6961-4264-9bb7-512d012d9f85)

**3. HTTP POST to create new user in database**

URL: http://localhost:5224/user/

HTTP method: POST

![2](https://github.com/user-attachments/assets/2e532362-90f3-4d25-a239-dbfc4a389aa6)

![3](https://github.com/user-attachments/assets/2dfddcc5-8912-435e-8a3e-845095546390)

**4. HTTP PUT to modify existing user ID in database**

URL: http://localhost:5224/user/4

HTTP method: PUT

![4](https://github.com/user-attachments/assets/7693d1af-ea91-4685-8943-b6125e85e266)

**5. HTTP GET on existing user id to check modification**

URL: http://localhost:5224/user/4

HTTP method: GET

![5](https://github.com/user-attachments/assets/c028bbcf-8f1e-4ee0-963e-72e08c6b5729)

**6. HTTP DELETE on existing user id**

URL: http://localhost:5224/user/4

HTTP method: DELETE

![6](https://github.com/user-attachments/assets/3a9240a1-8160-4b1a-b2cc-6d63795a8c55)

HTTP GET on deleted user ID will return expected HTTP request error status code

![7](https://github.com/user-attachments/assets/25ad2deb-e84e-43f1-ac1a-43a1277da39a)






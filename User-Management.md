## 1. How to check number of users present in the database?

Ans : 
<img width="466" height="127" alt="image" src="https://github.com/user-attachments/assets/871b7786-2463-4f54-9504-9c3f860ed0c3" />

## 2. How to check username present with the status?

Ans : 
<img width="696" height="323" alt="image" src="https://github.com/user-attachments/assets/1492dda6-fff5-4bc8-a4e7-c9da96a7e536" />

## 3. How to create user?

Ans : The user is created with the below statement, however by default it is created in "USERS" tablespace.
<img width="482" height="181" alt="image" src="https://github.com/user-attachments/assets/97c91eeb-43f2-4143-8696-bad61a19a608" />

## 4. After creating the user, can we able to connect to that user?

Ans :  NO
<img width="837" height="502" alt="image" src="https://github.com/user-attachments/assets/64c4afde-a24a-4e1d-87e2-163972416182" />

## 5. How to resolve this, which means how to connect to that user?

Ans : For that, we must give "create session" access to that user.

<img width="373" height="197" alt="image" src="https://github.com/user-attachments/assets/2ae8ce5d-7e1a-48cd-bc88-fa1d2a26cc1c" />

## 6. How to verify, whether the access is provided to that user?

Ans : We can check that by trying to connect on another terminal with the provided username and password.

<img width="782" height="280" alt="image" src="https://github.com/user-attachments/assets/5d7be276-1309-4718-908c-400aa4aba07d" />

## 7. How to create user in different tablespace?

Ans : While creating the user in different tablespace, the tablespace must exist, if not then you will be getting error message like this
<img width="947" height="152" alt="image" src="https://github.com/user-attachments/assets/98fcbcd9-c830-48e7-b3c4-991b06517ea4" />

To resolve this, we must create that new tablespace.
<img width="1147" height="86" alt="image" src="https://github.com/user-attachments/assets/172165c5-6989-4424-a516-7ea3f46d098a" />

After fulfilling all the criteria, the user will be created on different tablespace.
<img width="935" height="172" alt="image" src="https://github.com/user-attachments/assets/2d350358-2bd7-4a57-966a-08c2cee9e4db" />

## 8. Can we now able to create table on those users?

Ans : The answer is big "NO", because those users do not have the "create table" access.

## 9. How to give "create table" access to those users?

Ans : For Azad user
<img width="357" height="90" alt="image" src="https://github.com/user-attachments/assets/3db59d57-24a4-48c4-a6ac-69eba6c63ba7" />

For Pradip user
<img width="390" height="176" alt="image" src="https://github.com/user-attachments/assets/44c612d8-3eab-4562-ae23-83d9c444cf70" />

## 10. How to give quota to the user?

Ans : Without having quota set, the users no longer able to insert any data into the table.

For user Pradip, quota is already set while creating the user.

For user azad, it wasn't set initially, so we must set the quota.

<img width="437" height="203" alt="image" src="https://github.com/user-attachments/assets/36c54d65-bab9-46fe-b3fb-9612041eef70" />

## 11. How to check tables present on the specific users?

Ans : While running the below SQL statement, I have observed this personally that the table must be created on those users.
If not then no result will appear and it says "no rows selected"

Below is the screenshot of resultm, after creating tables on both the users.

<img width="946" height="378" alt="image" src="https://github.com/user-attachments/assets/47926e30-52e1-4602-963d-0c025624c068" />

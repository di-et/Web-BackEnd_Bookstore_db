# CPCS 449 Web Backend Engineering

## Assignment 2 — JWT Role-Based Authorization
API End points
|Methods | URL | Description|
---------|------------------------------|---------------------------------------------------------|
|  POST    |       /api/auth/register     |    Create a user with USER & ADMIN                    |
|  POST    |       /api/auth/register     |    Create a user                                      |
|  POST    |       /api/books             |    Create a new book                                  |
|  POST    |       /api/auth/login        |    Login in with Admin or User creditials             |
|  DELETE  |       /api/auth/{id}         |    Delete a book with USER creditials - return 403    |
|  DELETE  |       /api/auth/{id}         |    Delete a book with ADMIN creditials - return 200   |
|  DELETE  |       /api/auth/{id}         |    Delete a book that is NOT found - return 404       |


## POST            /api/auth/register
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2af3e2d7-174f-4db0-b123-101143c9bafc" />


## POST            /api/auth/register
<img width="1851" height="999" alt="image" src="https://github.com/user-attachments/assets/073bc820-e0f8-4333-9555-739942d5deaf" />

## POST            /api/books                  Create a new book
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/76e4158d-5466-49e4-8ba3-4064d79356f7" />

## POST            /api/auth/login             Login in with Admin or User creditials
ADMIN
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e11464ac-ae0c-4c0f-a6e6-25332fbe0aef" />

USER
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/83865ca3-7494-4b8c-bf4e-dfe9799e7910" />

## DELETE          /api/auth/{id}              Delete a book with USER creditials - return 403
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/47eb5de1-2c03-47e5-89ad-628269cecf03" />

## DELETE          /api/auth/{id}              Delete a book with ADMIN creditials - return 200
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/38bb6c7b-0256-4505-b9c4-0f50a7b9ecb9" />

## DELETE          /api/auth/{id}              Delete a book that is NOT found - return 404
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/c975bcc2-e8c1-4d98-a465-3ef6d2f6df93" />




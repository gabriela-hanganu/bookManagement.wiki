Bookshelf is an application started from scratch using Bolt.new and Windsurf!

https://bolt.new/

Prompt in Bolt:

`create a book management application using nodejs with supabase DB. I want APis for CRUD operations`

Bolt's answer:
- created application with the techstack required.
- created sql file for DB with the entire configuration
- created env file with correct configuration , but dummy values
- suggested me to connect to an supabase organization

![image](https://github.com/user-attachments/assets/beddcd5e-4f15-4c7c-9391-43ab82de1aec)

This action will trigger a open a dialog where we can created a DB with user and password. When click "Connect"

![image](https://github.com/user-attachments/assets/1776f9a7-08fd-45e4-a420-3c9f3da4b62a)

After this action we need to make sure that the env file has the new keys and credentials. If needed these details can be added manually. 

![image](https://github.com/user-attachments/assets/68d009db-61ee-4096-82b2-90b9e1ae1b09)
![image](https://github.com/user-attachments/assets/51ceaac2-9693-42ab-961e-2bfcd104414c)

Prompt in bolt:

`let's run the app`

Bolt's answer:
![image](https://github.com/user-attachments/assets/206d5c7e-c582-4c42-bbbe-c584701e0b6f)

![image](https://github.com/user-attachments/assets/e2330f50-8634-4090-ad54-2273419b6e2f)

Bolt has detected some issues, and has the option to attempt a fix. Finally I was able to run the application, see the results in the preview mode and I was able to switch between the ports to check the frontend and the backend part.

When trying to play with the application, noticed that submitting any action to the APIs, the application generated infinite loops and the application was frozen.

Next step: download the code,( or save it in github) and continue from there using windsurf
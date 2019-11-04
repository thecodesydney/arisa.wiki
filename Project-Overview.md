**Project Arisa**

Code.Sydney Pty Ltd, in partnership with Calo Services Pty Ltd is looking for seamless 'initial inquiry experience' of potential international students who want to study in Australia. It can also be considered as a Lead generation app. 

The app can be broken down into the following modules:

1. **Chatbot Module** - This is powered by Google Dialogflow. The chatbot module of the app will be deployed via a web app and FB messenger. This is the core of the project. We need to ensure that the bot has got all the data it needs for its training. We will also attempt to minimize broken dialogue during the initial inquiry and make sure the bot pretty much has the same knowledge or even better than a real human education agent. We will grab students email and phone at the end of the conversation.<br/> 

2. **Chat ETL(Extract-Transform-Load) Module** - This is a batch program which will extract chatbot conversation logs, do some data cleansing and reformatting ready for student database load. This batch program can run multiple times a day.<br/>

3. **Initial Responder Module** - After ingesting new potential student records in the table, the initial responder program will get all new entries from the students' database and email the summary of captured information back to the student with the auto-generated login/password to Arisa portal. In the same email, we will also inform the customer that once they managed to log in to Arisa's portal, they have the option to add more information and attachments. This can also be used on emailing stakeholders to alarm them of successful onboarding (sort of a heads up).<br/>

4. **Signup/Signin Module** Once we have valid records in the database, the education agents can now log in and see all potential students to filter and contact.<br/>

5. **Reporting Module** All stakeholders will have cyclical reports of the activities of the Arisa lead generation app for monitoring and control. Activity reports will be sent out via email to agents.<br/>

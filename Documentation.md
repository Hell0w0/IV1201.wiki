# Application documentation

### Basic information

- The programming language used for backend programming is **Java**. 
- The code is commented with **Java doc** comments.
- The application is a **server-side** rendering application with a **monolithic** architecture.
- The build-tool used is **Maven**.
- Frameworks used: **Spring Boot** and **Thymeleaf**.
- The source code for the application is available here on **Github**.
- The cloud platform used is **Heroku**, where the application is deployed.
- The database used is the **Heroku PostgreSQL** database.
- For every release, the application should be tested for the browsers: **Edge, Firefox, Chrome, Safari**.

### Data migration

- The old database data is migrated into the new database. The old database data lacks data in some columns of some rows. 
There has not been any handling of the lacking data yet. If the lack of data were to be handled it would be done in the following way.
    1. For all users lacking a password for their account, an e-mail would be sent to those users with a link to restore their passwords. Much like the way most websites do when a user wants to change a password.
    2. For all users lacking an e-mail, if the user has got an ongoing application, the application would automatically be rejected with the motivation of the fact that there is no way to contact the applicant. If the user is a recruiter, the recruiter works at the company and therefore would get a verbal order to fill in all the missing fields.
    3. If the user is missing a person number, they would receive an e-mail informing them to fill in all fields before their application can be handled.
    4. Users with an account, but without an application is not handled in any way, i.e it is ok to have an account without sending an application.
    5. All accounts missing any field, but that have an e-mail address registered, will be notified by e-mail to complete their profile.
    6. If there is an account without an e-mail registered, the account will be inactivated after three months.

### Implemented functions

**Create account**
- If any user wants to signup for an account, they need to fill in their personal information. The user will automatically be assigned the role of an applicant. Only the system admin can assign the role of a recruiter to a new user. 
- If the user has failed to enter any of the required fields, an error message will be returned.

**Login**
- The user signs in using their Username and Password.
- If the username or password field is left empty, an error message will be shown.
- If the sign-in is successful, the user gets signed in.

**Apply for a position**
- The applicant gets a list of expertise and can choose one of them, and enter how many years of experience the applicant has in that area. 
- The user can repeat the previous point until satisfied, entering all areas of expertise the applicant has, together with how many years of experience.
- When the user is satisfied, the button 'next' is pressed to bring the user to the next step.
- In this step, the user enters their availability periods. The user can specify more than one period of availability. 
- When the user is satisfied with their availability periods, they will click next to get to a summary page.

**Submitting the application**
- The user gets a summary of their application. There the user can choose to submit their application or cancel.

**Listing applications**
- When a recruiter wants to list applications, they can filter applications on areas of expertise. 

### Future functionality to be implemented
- Filter applications on parameters: Time period the applicant can work and name of the applicant.
- Show application.

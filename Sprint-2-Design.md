# Sprint 2 Design Diagrams


## System context diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/0a51e6f8-c31a-4ef3-9b4b-49ebed4fc651">
</p>


## Use case diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/d3db2cdd-f5ab-4491-8b18-6c528c08f52f">
</p>

## Main Use Cases with Basic and Alternative Flow:
 
**1. Create Customer Account Basic Flow:**
* The user accesses the account registration section.
* The system presents a registration form requesting necessary information such as first name, last name, email, date of birth, username, and password.
* The user provides the required information and submits the form. 
* The system validates the information and creates a customer account.
 
_**Alternative Flow: Existing Email Address**_
 
In Step 3 of the basic flow, if the provided username address is already associated with an existing account
* The system displays an error message indicating the email address is already in use. 
* The user is prompted to log in.
 
**2. Log In to Customer Account Basic Flow:**
* The user accesses the login page.
* The system presents a login form requesting the customer’s username and password.
* The user enters the login credentials and submits the form.
* The system verifies the credentials and grants access to the customer’s account dashboard.
 
_**Alternative Flow: Incorrect Credentials**_
 
In Step 3 of the basic flow, if the provided login credentials are incorrect:
* The system displays an error message indicating incorrect credentials. 
* The user is prompted to re-enter the login credentials.
 
**3. List of Travel Package Basic Flow:**
* The customer opens the Concordia Travel Web Application.
* The system displays a list of available travel packages with their details including flights, hotels, and activities.
 
_**Alternative Flow: Customize Travel Package**_
 
If the travel package does not contain the desired hotel or flight the customer wants
* The system allows the customer to create their own custom travel package.
* The user creates a custom travel package.
 
**4. Create Custom Travel Package Basic Flow:**
 
* The customer chooses to create a custom package.
* The system allows the customer to select individual components such as flights, hotels, and activities.
* The customer adds the desired components to their custom package.
* The system calculates the total cost of the custom package.
* The customer confirms the booking and proceeds to the payment.
* The system validates the payment information, creates a booking record, and sends a confirmation to the customer.
 
_**Alternative Flow: Edit Booking Departure Date**_
 
After the customer has created a custom travel package and reached the confirmation stage, if the customer decides to change the departure date
* The system allows the customer to select a new departure date.
* The user selects a new departure date and clicks on "Book".
* The system updates the booking record.
 
## Wireframes for main use cases
 Login/Register

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/eff5ea2a-f9b3-43c6-ba70-2df281c0587d">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/0431556b-3ab9-42b8-ac8a-745d095d5e4b">
</p>

 Travel Agent Dashboard/Create a new travel package

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/a036a934-bb04-4c39-b42f-e982e0d18321">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/606af572-32a4-45a8-a69d-a4ab20346df7">
</p>

Customer Dashboard/Create Booking/Customize Booking

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/9c586915-2e5a-4b40-a3ee-ce865eec3651">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/3d100061-5588-4c52-9724-580acca7f4ff">
</p>

## Software Architecture 

Functional View

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/2baa9a3d-91ce-441d-8114-aa2b930c09e9">

</p>

<p align="center">
<img width="665" alt="Screenshot 2023-06-10 at 12 56 15 AM" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/63301c8a-329e-4dce-b468-97ad42c46597">
</p>

<p align="center">
<img width="665" alt="Screenshot 2023-06-10 at 12 56 41 AM" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/2996a85e-593e-4509-8dd8-6bfece24657e">
</p>

<p align="center">
<img width="665" alt="Screenshot 2023-06-10 at 1 01 58 AM" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/24c94902-6693-4cef-9cae-e963ddcaf668">
</p>

<p align="center">
<img width="665" alt="Screenshot 2023-06-10 at 12 57 18 AM" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/310e5d35-dfff-4d6a-92ee-70c90bd494d8">
</p>

<p align="center">
<img width="665" alt="Screenshot 2023-06-10 at 1 02 10 AM" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/585151ce-bd6c-4059-b7a1-825896390ef3">
</p>

_The deployment view describes how the system's components are deployed across different hardware or software environments._

1. Presentation Layer: The presentation layer components, such as web pages, mobile apps, or desktop interfaces, are deployed on user devices or client-side platforms.

2. Application Layer: The application layer components, including the business logic and functionality, are deployed on a server-side platform. This platform can be hosted on cloud infrastructure or on-premises servers.

3. Domain Layer: The domain layer components, representing the core domain of the system, are implemented as libraries or modules within the application layer. They are deployed on the same server-side platform as the application layer.

4. Data Layer: The data layer components, responsible for data persistence and retrieval, are typically implemented using a database management system (DBMS). The DBMS can be hosted on a separate server or as part of the server-side platform.

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/673989da-9b10-427a-80e1-8bdb6d94c59e">
</p>

## Class Diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/bbca2359-e0f6-4d20-9ad8-6508ceb3fe63">
</p>


## Activity Diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/8fa90ccb-3ac1-4e1d-b01b-779f38e888aa">
</p>




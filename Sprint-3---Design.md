# Sprint 3 Design Diagrams


## System context diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/9a2086b3-f9d7-4c53-814e-341e54141284">
</p>


## Use case diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/29fe4fc3-d841-4c57-a665-5a42224ace54">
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

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/393676da-6c21-4959-8bd9-4ff872d9eb8e"> </p>

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/7fedf17d-4a81-4cd7-8651-5e30fbd8fa06"> </p>

Travel Agent Dashboard/Create a new travel package 

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/d8f8db6e-8c52-4c45-ac59-d1ccebfda125"> </p> 

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/8a49d3cb-0e56-408b-9af8-7be81550c66a"> </p>

Customer Dashboard/Create Booking/Customize Booking

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/00756665-a242-43a7-adf1-6b5faf06f058"> 

</p> <p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/572ed203-7349-435b-9e97-d793e6b76332"> </p>

Payment 

<p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/d12c1fc3-8105-4e6b-b161-3181ecc967be"
> 

</p> <p align="center"> <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/46474296/b2368955-4c4f-4cd6-a436-04077c054ba4
"> </p>

## Software Architecture 

### Functional View

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/6afbfc5c-b60a-49b1-8c99-7462b9c68b87">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/bfd46038-6312-4aa3-800f-85a3ad0b967a">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/646da1e5-7bb5-4d44-83d8-ede2266f0bc9">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/13e1a9c5-05cb-47af-bbf7-745b53c5d0b7">
</p>

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/4bf5188c-3f42-4876-940c-2e871380e30e">
</p>

Further, the code structure was designed in sync with the functional diagram evident from the snapshot shown below.

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/14e5f6fe-5183-4648-a0e3-ecfa34d52144">
</p>

### Deployment View

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/bfaf48aa-7f9c-437c-9ed3-3a89fcc596ed">
</p>

**1. Presentation Layer:** The presentation layer components, such as web pages, mobile apps, or desktop interfaces, are deployed on user devices or client-side platforms.

**2. Application Layer:** The application layer components, including the business logic and functionality, are deployed on a server-side platform. This platform can be hosted on cloud infrastructure or on-premises servers.

**3. Domain Layer:** The domain layer components, representing the core domain of the system, are implemented as libraries or modules within the application layer. They are deployed on the same server-side platform as the application layer.

**4. Data Layer:** The data layer components, responsible for data persistence and retrieval, typically use a database management system (DBMS). The DBMS can be hosted on a separate server or as part of the server-side platform.

**5. Payment Processing Service:** The payment processing component integrates with a payment processing API, such as STRIPE. This API may be hosted externally or on a separate server dedicated to handling payment transactions.

**6. External Services:** The system may integrate with external services, such as email notification services or reporting services, to handle notifications and generate reports. These services may be hosted externally or on separate servers.

The deployment view considers the distribution and hosting of different components in the system, which can be deployed across multiple servers or cloud services based on scalability, performance, and availability requirements. Additionally, security considerations, load balancing, and fault tolerance measures may also need to be implemented based on the system's needs and constraints.


## Sequence diagrams

### Admin sequence diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/584af85e-02fc-4d6f-a762-a3be77568541">
</p>

### Travel agent sequence diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/8eee943b-379f-4571-8fca-dad01ce62ddf">
</p>

### Customer Sequence Diagram 

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/205c95e7-a67f-4cbe-b3a3-f8e769441220">
</p>

## Class Diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/d95b45de-ed36-4bbb-9817-7fa111194649">
</p>

## Activity Diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/59483225/ec4bc6cf-c29c-4052-8e0d-6c8f39a7cd3a">

</p>
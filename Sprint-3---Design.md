# Sprint 3 Design Diagrams


## System context diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/9a2086b3-f9d7-4c53-814e-341e54141284">
</p>


## Use case diagram

<p align="center">
  <img src="">
</p>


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
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/b0cfc723-64c5-47d3-b5e5-cb0c16c1822b">
</p>

### Travel agent sequence diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/90ba2654-0351-4c33-8450-dd182eec4efc">
</p>

### Customer Sequence Diagram 

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/33e10f52-6157-4f1a-8c5d-232450a7c313">
</p>

## Class Diagram

<p align="center">
  <img src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133191668/524d6498-4d7f-419e-bf8a-03ef64f817f3">
</p>


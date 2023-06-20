<img width="1239" alt="Screenshot 2023-05-19 at 7 44 51 PM" src="https://github.com/visnunathan8/The-Innovators---Concordia-Travel-Web-Application/assets/30067377/0a2e5b57-3699-453f-9352-01d90e62523c">

***

# Sprint 3 Review Meeting

## Meeting Agenda

### Date: 19th June 2023
### Time: 4 pm to 5 pm
### Location: LB 518 Webster Library

***

### Purpose

The purpose of the Sprint Review Meeting was to review the progress made during sprint 3 and to discuss the overall completed product tasks.

### Agenda

* Review of Sprint Goals
* Review of tasks completed 
* Demo of Completed Application
* Challenges and shortcomings


***
## Review of Sprint Goals

During Sprint 3, it was decided that epics 3 and 5 will be implemented. Additionally, there were 5 user stories considered for implementation based on the Sprint 2 backlogs. The user stories that were dealt with are as follows:

_**a) Backlogs of Sprint 2**_

1. As the admin, I want validation to be implemented to ensure that customers and agents enter valid data and receive appropriate error messages for any invalid inputs.
2. As a customer, I want to be redirected to the login page after completing the registration process so that I can continue using the application seamlessly.
3. As a customer, I want to be able to modify the departure date of my booking so that I can make necessary changes to my itinerary.
4. As a customer, I want to be able to edit my profile details so that I can keep my information up to date and accurate.
5. As a customer, I want the custom package's total cost to be calculated based on the selected components so that I can see the overall cost of my customized package.

_**b) Epics 3 and 5**_

6. As the admin, I want to be able to create a new travel agent, so that I can effectively manage the agent’s information.
7. As the admin, I want to be able to modify agent accounts so that I can easily update and maintain their account details.
8. As the admin, I want to be able to create a report, so that I can generate comprehensive reports on agent activities and package bookings.
9. As the admin, I want to view reports on bookings and revenue so that I can analyze the performance of agents and make informed decisions.
10. As the admin, I want to generate notifications so that agents can receive timely updates on package bookings, cancellations, and other important events.
11. As the admin, I want to send notifications to customers and agents so that I can keep them informed about important updates and changes.
12. As the Customer, I want to be able to make  payments for my bookings.

***

## Review of Tasks Completed

During the review meeting, the status of the tasks based on selected user stories to be implemented was discussed and is shown in the table below.
<html>
<head>
</head>
<body>
<table>
  <thead>
    <tr>
      <th>Item ID</th>
      <th>Story</th>
      <th>Task</th>
      <th>Implementaion Status</th> 
    </tr>
  </thead>
  <tbody>
 <tr>
      <td style="text-align: center;">1</td>
      <td style="text-align: center;">As the admin, I want validation to be implemented to ensure that customers and agents enter valid data and receive appropriate error messages for any invalid inputs.</td>
      <td style="text-align: center;">Define validation rules for customer and agent data fields.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement frontend validation logic to validate input fields in registration and account update forms.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Display appropriate error messages for invalid inputs.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend validation logic to ensure data integrity and consistency.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
 <tr>
      <td style="text-align: center;">2</td>
      <td style="text-align: center;">As a customer, I want to be redirected to the login page after completing the registration process so that I can continue using the application seamlessly.</td>
      <td style="text-align: center;">Implement a registration form for customers.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a redirection mechanism to redirect customers to the login page after successful registration.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">3</td>
      <td style="text-align: center;">As a customer, I want to be able to modify the departure date of my booking so that I can make necessary changes to my itinerary.</td>
      <td style="text-align: center;">Design a UI component to display and allow modification of the departure date.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update the departure date in the booking record.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">4</td>
      <td style="text-align: center;">As a customer, I want to be able to edit my profile details so that I can keep my information up to date and accurate.</td>
      <td style="text-align: center;">Design a UI component to display and allow editing of profile details.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update the customer's profile details in the database.</td>
      <td style="text-align: center;">In Progress</td>
    </tr>
<tr>
      <td style="text-align: center;">5</td>
      <td style="text-align: center;">As a customer, I want the custom package's total cost to be calculated based on the selected components so that I can see the overall cost of my customized package.</td>
      <td style="text-align: center;">Implement backend logic to calculate the total cost of the custom package based on the selected flights, hotels, and activities.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Update the UI to display the calculated cost to the customer.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">6</td>
      <td style="text-align: center;">As the admin, I want to be able to create a new travel agent, so that I can effectively manage the agent’s information.</td>
      <td style="text-align: center;">Design an admin interface to create new travel agent accounts.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to create and store new travel agent accounts in the database.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">7</td>
      <td style="text-align: center;">As the admin, I want to be able to modify agent accounts so that I can easily update and maintain their account details.</td>
      <td style="text-align: center;">Design an admin interface to view and modify agent account details.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update and save changes to agent account details.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">8</td>
      <td style="text-align: center;">As the admin, I want to be able to create a report, so that I can generate comprehensive reports on agent activities and package bookings.</td>
      <td style="text-align: center;">Define the requirements and structure of the report.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a report generation mechanism in the admin interface.</td>
      <td style="text-align: center;">Completed</td>
</tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to fetch and process the necessary data for generating the report.</td>
      <td style="text-align: center;">Completed</td>
</tr>
  <tr>
      <td style="text-align: center;">9</td>
      <td style="text-align: center;">As the admin, I want to view reports on bookings and revenue so that I can analyze the performance of agents and make informed decisions.</td>
      <td style="text-align: center;">Design a UI component to display bookings and revenue reports.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to calculate and retrieve the required data for the reports.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Display the reports in a visually appealing and informative format.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
<tr>
      <td style="text-align: center;">10</td>
      <td style="text-align: center;">As the admin, I want to generate notifications so that agents can receive timely updates on package bookings, cancellations, and other important events.</td>
      <td style="text-align: center;">Define the types of notifications to be generated.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a notification system for sending notifications to agents.</td>
      <td style="text-align: center;">Completed</td>
 </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to generate and send notifications based on relevant events.</td>
      <td style="text-align: center;">Completed</td>
 </tr>
<tr>
      <td style="text-align: center;">11</td>
      <td style="text-align: center;">As the admin, I want to send notifications to customers and agents so that I can keep them informed about important updates and changes.</td>
      <td style="text-align: center;">Design a notification system for sending notifications to customers.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to generate and send notifications to customers based on relevant events.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
 <tr>
      <td style="text-align: center;">12</td>
      <td style="text-align: center;">As the Customer, I want to be able to make  payments for my bookings.</td>
      <td style="text-align: center;">Integrate a payment gateway or service into the application.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a payment interface to capture payment information from customers.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to process and verify payments.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Update the booking status and provide confirmation to the customer upon successful payment.</td>
      <td style="text-align: center;">Completed</td>
    </tr>
</tbody>
</table>
</body>
</html>


***
## Demo of Completed Work

At the end of Sprint 3, the demo of the completed work has been presented using video evidence accessible through the link provided below.
* [LINK OF THE DEMO VIDEO 1 FOR SPRINT 3](https://drive.google.com/file/d/1SafuTr98md0gIygpfIno5EkoA1PGxofi/view?usp=drive_link)
* [LINK OF THE DEMO VIDEO 2 FOR SPRINT 3](https://drive.google.com/file/d/1dO51FMV_jXEpxOgH1dPb-6dJvFV2RGyT/view?usp=drive_link)

Further, the demo of the completed work can be represented using user experience as presented below.
* **Travel Agent _(EPIC 3)_**: A travel agent is able to login to the web application by entering his username and password. He is able to add, modify and delete agents. He is able to create a report based on customer bookings and bookings by destination.

* **Customer _(EPIC 5)_**: A customer is able to login to the web application by entering his username and password. He is able to make a booking and pay for the booking. 


***

## Time Taken

The estimated time during the sprint 3 planning meeting versus the actual time taken to complete each task as recorded by the responsible member is shown in the table below,

<html>
<head>
</head>
<body>
<table>
  <thead>
    <tr>
      <th>Item ID</th>
      <th>Story</th>
      <th>Task</th>
      <th>Estimated time to complete (in hrs)</th>
      <th>Actual time taken to complete (in hrs)</th>
    </tr>
  </thead>
  <tbody>
 <tr>
      <td style="text-align: center;">1</td>
      <td style="text-align: center;">As the admin, I want validation to be implemented to ensure that customers and agents enter valid data and receive appropriate error messages for any invalid inputs.</td>
      <td style="text-align: center;">Define validation rules for customer and agent data fields.</td>
      <td style="text-align: center;">0:15</td>
      <td style="text-align: center;">0:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement frontend validation logic to validate input fields in registration and account update forms.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Display appropriate error messages for invalid inputs.</td>
      <td style="text-align: center;">0:15</td>
      <td style="text-align: center;">0:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend validation logic to ensure data integrity and consistency.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">0:30</td>
    </tr>
 <tr>
      <td style="text-align: center;">2</td>
      <td style="text-align: center;">As a customer, I want to be redirected to the login page after completing the registration process so that I can continue using the application seamlessly.</td>
      <td style="text-align: center;">Implement a registration form for customers.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">0:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a redirection mechanism to redirect customers to the login page after successful registration.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
<tr>
      <td style="text-align: center;">3</td>
      <td style="text-align: center;">As a customer, I want to be able to modify the departure date of my booking so that I can make necessary changes to my itinerary.</td>
      <td style="text-align: center;">Design a UI component to display and allow modification of the departure date.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update the departure date in the booking record.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">0:30</td>
    </tr>
<tr>
      <td style="text-align: center;">4</td>
      <td style="text-align: center;">As a customer, I want to be able to edit my profile details so that I can keep my information up to date and accurate.</td>
      <td style="text-align: center;">Design a UI component to display and allow editing of profile details.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update the customer's profile details in the database.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">1:30</td>
    </tr>
<tr>
      <td style="text-align: center;">5</td>
      <td style="text-align: center;">As a customer, I want the custom package's total cost to be calculated based on the selected components so that I can see the overall cost of my customized package.</td>
      <td style="text-align: center;">Implement backend logic to calculate the total cost of the custom package based on the selected flights, hotels, and activities.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">1:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Update the UI to display the calculated cost to the customer.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
<tr>
      <td style="text-align: center;">6</td>
      <td style="text-align: center;">As the admin, I want to be able to create a new travel agent, so that I can effectively manage the agent’s information.</td>
      <td style="text-align: center;">Design an admin interface to create new travel agent accounts.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to create and store new travel agent accounts in the database.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">2:00</td>
    </tr>
<tr>
      <td style="text-align: center;">7</td>
      <td style="text-align: center;">As the admin, I want to be able to modify agent accounts so that I can easily update and maintain their account details.</td>
      <td style="text-align: center;">Design an admin interface to view and modify agent account details.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to update and save changes to agent account details.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">2:00</td>
    </tr>
<tr>
      <td style="text-align: center;">8</td>
      <td style="text-align: center;">As the admin, I want to be able to create a report, so that I can generate comprehensive reports on agent activities and package bookings.</td>
      <td style="text-align: center;">Define the requirements and structure of the report.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">0:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a report generation mechanism in the admin interface.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
</tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to fetch and process the necessary data for generating the report.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">1:30</td>
</tr>
  <tr>
      <td style="text-align: center;">9</td>
      <td style="text-align: center;">As the admin, I want to view reports on bookings and revenue so that I can analyze the performance of agents and make informed decisions.</td>
      <td style="text-align: center;">Design a UI component to display bookings and revenue reports.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to calculate and retrieve the required data for the reports.</td>
      <td style="text-align: center;">2:00</td>
      <td style="text-align: center;">2:30</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Display the reports in a visually appealing and informative format.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
<tr>
      <td style="text-align: center;">10</td>
      <td style="text-align: center;">As the admin, I want to generate notifications so that agents can receive timely updates on package bookings, cancellations, and other important events.</td>
      <td style="text-align: center;">Define the types of notifications to be generated.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a notification system for sending notifications to agents.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
 </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to generate and send notifications based on relevant events.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
 </tr>
<tr>
      <td style="text-align: center;">11</td>
      <td style="text-align: center;">As the admin, I want to send notifications to customers and agents so that I can keep them informed about important updates and changes.</td>
      <td style="text-align: center;">Design a notification system for sending notifications to customers.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to generate and send notifications to customers based on relevant events.</td>
      <td style="text-align: center;">1:00</td>
      <td style="text-align: center;">1:30</td>
    </tr>
 <tr>
      <td style="text-align: center;">12</td>
      <td style="text-align: center;">As the Customer, I want to be able to make  payments for my bookings.</td>
      <td style="text-align: center;">Integrate a payment gateway or service into the application.</td>
      <td style="text-align: center;">1:30</td>
      <td style="text-align: center;">2:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Design a payment interface to capture payment information from customers.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
 <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Implement backend logic to process and verify payments.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
  <tr>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">Update the booking status and provide confirmation to the customer upon successful payment.</td>
      <td style="text-align: center;">0:30</td>
      <td style="text-align: center;">1:00</td>
    </tr>
</tbody>
</table>
</body>
</html>

**A Gantt chart of the timeline is also presented**

<p align="center">
<img width="1502" alt="Gantt Chart" src="https://github.com/visnunathan8/COEN6311AA_INNOVATORS/assets/133378359/447450d1-f41b-459e-b0d5-be50121a6c65">
</p>

Further, as reported and discussed, on average, the time taken for each of the following activities is as shown below.

## Meetings

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-79059d20-7fff-8867-468e-1dcd8cfc2047"><div dir="ltr" style="margin-left:0pt;" align="center">

Member ID | Recorded time taken (in hrs) | Mean
-- | -- | --
M1 | 4 | 
M2 | 4 |
M3 | 4 | 4 hours
M4 | 4 |
M5 | 4 |

</div></b><!--EndFragment-->
</body>
</html>

## Task completion

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-2b4860d8-7fff-c94e-dc28-93406b5f395e"><div dir="ltr" style="margin-left:0pt;" align="center">

Member ID | Recorded time taken (in hrs) | Mean
-- | -- | --
M1 | 25 | 
M2 | 20 |
M3 | 18 | 20.6 hours 
M4 | 20 |
M5 | 20 |

</div></b><!--EndFragment-->
</body>
</html>

## Fixing bugs

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a641c347-7fff-56d5-3ada-6f8724478f0e"><div dir="ltr" style="margin-left:0pt;" align="center">

Member ID | Recorded time taken (in hrs) | Mean
-- | -- | --
M1 | 10 | 
M2 | 7 | 
M3 | 15 | 9.8 hours
M4 | 8 |
M5 | 9 |

</div></b><!--EndFragment-->
</body>
</html>

## Learning New Technology 

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ea73398f-7fff-5295-0a89-679da72a01ff"><div dir="ltr" style="margin-left:0pt;" align="center">

Member ID | Recorded time taken (in hrs) | Mean
-- | -- | --
M1 | 8 | 
M2 | 7 |
M3 | 8 | 7.6 hours
M4 | 8 |
M5 | 7 |

</div></b><!--EndFragment-->
</body>
</html>

## Documentation

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a3256e71-7fff-fea8-5e50-06ee3cb3bb3a"><div dir="ltr" style="margin-left:0pt;" align="center">

Member ID | Recorded time taken (in hrs) | Mean
-- | -- | --
M1 | 7 | 
M2 | 9 |
M3 | 8 | 8.8 hours
M4 | 10 |
M5 | 10 |

</div><br /></b><!--EndFragment-->
</body>
</html>

Therefore, we conclude that the Sprint 3 took a total of approximately 50 hours for each member over a period of ten days. Hence, each member put in an average time of about 5 hours every day including all the different activities mentioned above. This was discussed to be exceptional teamwork and an excellent effort and input from the team despite the hurdles and shortcomings that we faced in the middle of the sprint.
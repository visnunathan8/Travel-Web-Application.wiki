# Testing Report Sprint 3

## Introduction

Agile software development requires that the portion of code designed and implemented during a sprint be tested during this same sprint. As
such, the features implemented for sprint have been tested manually.

### Item PASS/FAIL Criteria:

The classes and the test cases have binary **pass/fail** criteria. For example, when the testing page login, the test passes if the application navigates to the correct page and fails otherwise.

***

## Testing

Test plans were developed for each of the use cases implemented during this sprint. Each use case was subdivided into as many test cases as 
necessary. These test cases are meant to cover all possible user actions to ensure the system is robust and reacts as the user expects.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-36a49351-7fff-cf59-bd4c-6299100bfaae"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 12pt 0pt;"><br /></p><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC01: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Make payments</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC01 | Use Case Names | Make Payments
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Visnu
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Booking window |  
Description |   | The user enters/clicks the selected package with the departure date, completing the booking and saving being valid. |  
Inputs | Values | Expected Output | Results
Integrate a payment gateway or service into the application.(StripeAPI) |   | Able to integrate a payment gateway or service into the application. | PASS
Payment interface to capture payment information from customers. |   | Able to input card number, expiry date,cvc in the fields to complete payment | PASS
Pay for booking |   | Able to complete booking by entering details and proceeding to use the button “Pay”. | PASS
Pay button in the payment interface clicked. Successful case. |   | Able to see Green check mark authenticating the payment . | PASS
Pay button in the payment interface clicked. Unsuccessful case. |   | Able to see Red cross mark  not authenticating the payment . | PASS

</div><br /><br /></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-51e3bf67-7fff-4888-e5fb-cb93856e8961"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC02: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Notifications</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC02 | Use Case Names | Send Notifications, Booking
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Sunitha
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Travel agent home page window |  
Description |   | Ideal case when valid, notifications sent to travel agent when booking is confirmed or cancelled. |  
Inputs | Values | Expected Output | Results
Customer places booking in customer view. |   | Customer is able to see booking highlighted stating approval of a booked package. | PASS
Travel agent logs into the system. |   | Able to login and view home page. | PASS
Click on notification status bar to view new notifications. |   | Able to view new updated booking of Customer with Customer ID and Booking with Package ID. | PASS

</div><br /><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-24fa926a-7fff-a7f8-731f-d17b73b49e1c"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC03: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Generate reports</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC03 | Use Case Names | View report, Booking,Access account(Admin)
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Hani
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Admin view window |  
Description |   | The admin generates reports retrieved with informations from the booking and thatdata being valid. |  
Inputs | Values | Expected Output | Results
Access the admin interface of the travel website. |   | Able to  access admin interface without any issues. | PASS
Clicking on Customer Reports section |   | Able to click on Customer report section to see another page view open | PASS
Customer Report generated being seen. Default column graph view should be seen. |   | Able to see reporting feature for customer report and booking count being visible and functioning in default column graph view. | PASS
Change view to Bar graph mode. |   | Able to see reporting feature for customer report and booking count being visible and functioning in bar graph view. | PASS
Change view to Pie graph mode. |   | Able to see reporting feature for customer report and booking count being visible and functioning in pie graph view. | PASS
Clicking on Booking Reports section |   | Able to click on Booking report section to see another page view open | PASS
Booking Report generated being seen. Default column graph view should be seen. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default column graph view. | PASS
Change view to Bar graph mode. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default bar graph view. | PASS
Change view to Pie graph mode. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default pie graph view. | PASS

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-05e2b56a-7fff-f975-77e8-972d62d371e8"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC04: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Create, modify and delete travel agent</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC04 | Use Case Names | Travel agent
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Basu
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Admin view ->travel agent window |  
Description |   | The admin enters/clicks the create agent to create new agent, edit and delete agents with the respective buttons all being provided the information enter is true and valid. |  
Inputs | Values | Expected Output | Results
Access the admin interface of the travel website. |   | Able to  access admin interface without any issues. | PASS
Clicking on Travel Agent section |   | Able to click on Travel agent section to see another page view open with customer information being displayed. | PASS
Clicking on add agent. |   | Able to see pop up form for travel agent information requesting agent name, location username and password to be entered. | PASS
Submit the form to create the travel agent. |   | Able to create new agent | PASS
Verify if the travel agent is successfully created and added to the system. |   | Able to see the travel agent's information was accurately stored in the system.. | PASS
Booking Report generated being seen. Default column graph view should be seen. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default column graph view. | PASS
Change view to Bar graph mode. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default bar graph view. | PASS
Change view to Pie graph mode. |   | Able to see reporting feature for booking report and booking count being visible and functioning for destinations in default pie graph view. | PASS

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-f1ada28a-7fff-24da-63a5-64391ece42a8"><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC05: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Custom package</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC05 | Use Case Names | Travel agent
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Sunitha
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Customer view |  
Description |   | The customer enters/clicks the create custom package to create new package with the respective buttons all being provided the information enter is true and valid. |  
Inputs | Values | Expected Output | Results
Access the customer interface of the travel website. |   | Able to access the customer interface without any issues. | PASS
Navigate to the custom package creation page. |   | Able to The custom package creation page was visible and functional. | PASS
Select the desired components for the package, such as flights, hotels, and activities. |   | The system allows the customer to select the desired components for the package. | PASS
Verify that the system displays the individual costs for each selected component. |   | The individual costs of each selected component were displayed correctly. | PASS
Check that the system calculates the total cost of the package based on the selected components. |   | The system accurately calculated the total cost of the package based on the selected components.. | PASS
The calculated total cost matched the expected total cost based on the individual component costs. |   | Able to check the calculated total cost matching the expected total cost based on the individual component costs. | PASS

</div></b><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a0447355-7fff-4fcc-ebc7-f80b13aec473"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UC06: </span><span style="font-size:12pt;font-family:Arial;color:#0e1116;background-color:#ffffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Redirect to Login</span></p><div dir="ltr" style="margin-left:-32.25pt;" align="left">

Belongs To | UC06 | Use Case Names | Access account
-- | -- | -- | --
Developer(s) | Visnu, Hani, Sunitha, Basu, Pradheep | Tester(s) Name | Pradheep
Test Environment | localhost |   |  
Dependencies | Internet Connection | In the Customer view |  
Description |   | The customer enters information in the Registration form to create new account being provided the information enter is true and valid. |  
Inputs | Values | Expected Output | Results
Access the customer interface of the travel website. |   | The customer interface was accessible without any issues. | PASS
Navigate to the registration page. |   | The registration page was visible and functional. | PASS
Fill in the required registration information, such as name, Username,date of birth and password. |   | Able to Fill in the required registration information, such as name, Username,date of birth and password. | PASS
Submit the registration form. |   | The registration form allowed the customer to enter the required information. | PASS
Observe the resulting page or the redirection after form submission. |   | After submitting the registration form, the system processed the registration and displayed a resulting page or redirected the customer. | PASS
Verify that the customer is redirected to the login page. |   | The customer was successfully redirected to the login page. | PASS
</div><br /></b><!--EndFragment-->
</body>
</html>


<h1> The Link to Automation Testing :</h1>

https://drive.google.com/file/d/1bCplYOnvd4nOzEHG7pMdWUxNN6eef54H/view?usp=sharing
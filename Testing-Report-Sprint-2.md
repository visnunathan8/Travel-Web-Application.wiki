# Testing Report

## Introduction

Agile software development requires that the portion of code designed and implemented during a sprint be tested during this same sprint. As
such, the features implemented for sprint have been tested manually.

### Item PASS/FAIL Criteria:

The classes and the test cases have binary **pass/fail** criteria. For example, when the testing page login, the test passes if the application navigates to the correct page and fails otherwise.

***

### Inspections:

<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | Admin |  --
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | TravelAgent  |  --
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | Customer | --  
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | TravelPackages |  --
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>

<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | Flights |  --
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | Activities  |  --
Inspection Item | Checked by:xxxxxxxx | Approved 
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->

Inspection Items | Description | Status
-- | -- | --
Class Name | Hotels |  --
Inspection Item | Checked by:xxxxxxxx |  Approved
Variables and methods following naming convention |Follows naming convention standards(camelCase) |  Yes
Code duplication in functions | No duplicate functionality |  Yes
Results | Expected outcome or behavior when the test case is executed |  PASS
<!--EndFragment-->
</body>
</html>

***

## Testing

Test plans were developed for each of the use cases implemented during this sprint. Each use case was subdivided into as many test cases as 
necessary. These test cases are meant to cover all possible user actions to ensure the system is robust and reacts as the user expects.

_**UC01: Access Account**_

* Customer Registration

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC01 | **Use Case Name** | Access Account |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Pradheep |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the register window |  |
| **Description** |  |  The user enters a username assuming First name, Last name, email address, and password and username are valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|first name with only letters |Hani|Able to register|PASS|
|last name with only letters |Saravanan|Able to register|PASS|
|first name with special character |Hani@|Able to register|FAIL|
|last name with special character |Saravanan@|Able to register|FAIL|
|first name with number |Hani3|Able to register|FAIL|
|last name with number |Saravanan3|Able to register|FAIL|
|no input first name  ||Able to register|FAIL|
|no input last name ||Able to register|FAIL|
|email ID with string input |HaniSaravanan@gmail.com|Able to register|PASS|
|email ID without input  ||Able to register|FAIL|
|Password with alphanumerical set |Saravanan0798|Able to register|PASS|
|Password with string set |Saravanan#0798|Able to register|PASS|
|Password with no input ||Throw error message|PASS|
|Username with alphanumerical set |Saravanan0798|Able to register|PASS|
|Username with string set |Saravanan#0798|Able to register|PASS|
|Username with no input ||Throw error message|PASS|


* Customer Login

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC01 | **Use Case Name** | Access Account |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Pradheep |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Login window |  |
| **Description** |  |  The user enters a username assuming the password and username are valid and called from registration.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Password with alphanumerical set |Saravanan0798|Able to register|PASS|
|Password with string set |Saravanan@0798|Able to register|PASS|
|Password with no input ||Throw error message|PASS|
|Username with alphanumerical set |Saravanan0798|Able to register|PASS|
|Username with string set |Saravanan@0798|Able to register|PASS|
|Username with no input ||Throw error message|PASS|

* Travel Agent Registration

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC01 | **Use Case Name** | Access Account |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Pradheep |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the register window |  |
| **Description** |  |  The user enters a username assuming First name, Last name, email address, and password and username are valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Travel agent name with only letters |Hani|Able to register|PASS|
|Travel agent name with special character |Hani@|Able to register|FAIL|
|Travel agent name with number |Hani3|Able to register|FAIL|
|no input Travel agent name  ||Able to register|FAIL|
|Password with alphanumerical set |Saravanan0798|Able to register|PASS|
|Password with string set |Saravanan#0798|Able to register|PASS|
|Password with no input ||Throw error message|PASS|
|Username with alphanumerical set |Saravanan0798|Able to register|PASS|
|Username with string set |Saravanan#0798|Able to register|PASS|
|Username with no input ||Throw error message|PASS|
|Location with alphanumerical set |Montreal0798|Able to register|FAIL|
|Location with string set |Montreal#0798|Able to register|FAIL|
|Location with no input ||Throw error message|PASS|
|Location with only letters |Montreal|Able to register|PASS|


* Travel Agent Login

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC01 | **Use Case Name** | Access Account |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Pradheep |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Login window |  |
| **Description** |  |  The user enters a username assuming the password and username are valid and called from registration.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Password with alphanumerical set |Saravanan0798|Able to register|PASS|
|Password with string set |Saravanan@0798|Able to register|PASS|
|Password with no input ||Throw error message|PASS|
|Username with alphanumerical set |Saravanan0798|Able to register|PASS|
|Username with string set |Saravanan@0798|Able to register|PASS|
|Username with no input ||Throw error message|PASS|

_**UC02: Flights**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC02 | **Use Case Name** | Flights |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the flights window |  |
| **Description** |  |  The user enters Airline , Flight no., Ticket price, No. of seats are assumed valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Airline name with only letters |Air Canada|Able to input/edit|PASS||
|Airline name with special character |Air Canada@|Able to input/edit|FAIL|
|Airline name with alphanumerical |AirCanada12313|Able to input/edit|FAIL|
|no input Airline name ||Able to input/edit|FAIL|
|Flight no. with string input |43s456dvg|Able to input/edit|FAIL|
|Flight no without input  ||Able to input/edit|FAIL|
|Flight no with only letters |AirCanadaqaqw|Able to input/edit|FAIL|
|Flight no with only number |67890|Able to input/edit|PASS|
|Ticket price with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|Ticket price with string set |Saravanan#0798|Able to input/edit|FAIL|
|Ticket price with no input ||Throw error message|PASS|
|Ticket price with only numerical |7982|Able to input/edit|PASS|
|No. of seats with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|No. of seats with string set |Saravanan#0798|Able to input/edit|FAIL|
|No. of seats with no input ||Throw error message|PASS|
|No. of seats with only numerical |68|Able to input/edit|PASS|

_**UC03: Travel Packages**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC03 | **Use Case Name** | Travel Packages |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Travel Packages window |  |
| **Description** |  |  The user enters the Travelpackagename, FlightID, HotelID, ActivitiesID, Source, Destination, No. of Days, Total Price is assumed valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Travelpackagename with only letters |Dubai|Able to input/edit|PASS||
|Travelpackagename with special character |Dubai@|Able to input/edit|FAIL|
|Travelpackagename with alphanumerical |Dubai12313|Able to input/edit|FAIL|
|no input Travelpackagename ||Able to input/edit|FAIL|
|FlightID without input  ||Throw error message|PASS|
|FlightID with only number drop-down |3|Able to edit|PASS|
|HotelID without input  ||Throw error message|PASS|
|HotelID with only number drop-down |3|Able to edit|PASS|
|ActivitiesID without input  ||Throw error message|PASS|
|ActivitiesID with only number drop-down |3|Able to edit|PASS|
|Source name with only letters |Montreal|Able to input/edit|PASS||
|Source name with special character |Montreal@|Able to input/edit|FAIL|
|Source name with alphanumerical |Montreal12313|Able to input/edit|FAIL|
|no input Source name ||Able to input/edit|FAIL|
|Destination name with only letters |Dubai|Able to input/edit|PASS||
|Destination name with special character |Dubai@|Able to input/edit|FAIL|
|Destination name with alphanumerical |Dubai12313|Able to input/edit|FAIL|
|no input Destination name ||Able to input/edit|FAIL|
|Total Price with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|Total Price with string set |Saravanan#0798|Able to input/edit|FAIL|
|Total Price with no input ||Throw error message|PASS|
|Total Price with only numerical |7982|Able to input/edit|PASS|
|No. of Days with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|No. of Days with string set |Saravanan#0798|Able to input/edit|FAIL|
|No. of Days with no input ||Throw error message|PASS|
|No. of Days with only numerical |68|Able to input/edit|PASS|

_**UC04: Hotels**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC02 | **Use Case Name** | Hotels |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Hotels window |  |
| **Description** |  |  The user enters HotelName, Location, Price per night, and Amenities are assumed valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|HotelName with only letters |Staycation|Able to input/edit|PASS||
|HotelName with special character |Staycation@|Able to input/edit|PASS|
|HotelName with alphanumerical |Staycation12313|Able to input/edit|PASS|
|no input Airline name ||Able to input/edit|FAIL|
|Location name with only letters |Montreal|Able to input/edit|PASS||
|Location name with special character |Montreal@|Able to input/edit|FAIL|
|Location name with alphanumerical |Montreal12313|Able to input/edit|FAIL|
|no input Location name ||Able to input/edit|FAIL|
|Price per night with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|Price per night with string set |Saravanan#0798|Able to input/edit|FAIL|
|Price per night with no input ||Throw error message|PASS|
|Price per night with only numerical |7982|Able to input/edit|PASS|
|Amenities with alphabetic characters set |Wifi|Able to input/edit|PASS|
|Amenities with string set |Wifi#0798|Able to input/edit|FAIL|
|Amenities with no input ||Throw error message|PASS|
|Amenities with only numerical |68|Able to input/edit|FAIL|

_**UC05: Activities**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC02 | **Use Case Name** | Activities |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Activities window |  |
| **Description** |  |  The user enters ActivityID, ActivityName, Location, Duration, Description, and Price are assumed valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|ActivityID with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|ActivityID with string set |Saravanan#0798|Able to input/edit|FAIL|
|ActivityID with no input ||Throw error message|PASS|
|ActivityID with only numerical |4|Able to input/edit|PASS|
|ActivityName with only letters |Hike|Able to input/edit|PASS||
|ActivityName with special character |Hike@|Able to input/edit|PASS|
|ActivityName with alphanumerical |Hike123|Able to input/edit|PASS|
|no input ActivityName ||Able to input/edit|FAIL|
|Location name with only letters |Montreal|Able to input/edit|PASS||
|Location name with special character |Montreal@|Able to input/edit|FAIL|
|Location name with alphanumerical |Montreal12313|Able to input/edit|FAIL|
|no input Location name ||Able to input/edit|FAIL|
|Duration with only alphanumerical |60 min|Able to input/edit|FAIL|
|Duration with special character |60 @|Able to input/edit|FAIL|
|Duration with only numerical |60|Able to input/edit|PASS|
|no input Duration ||Able to input/edit|FAIL|
|Description with alphanumerical set |Nice hike at 60 North|Able to input/edit|PASS|
|Description with string set |Nice hike @ 60 North|Able to input/edit|PASS|
|Description with no input ||Throw error message|PASS|
|Description with only numerical |60 North|Able to input/edit|PASS|
|Price  with alphanumerical set |only0798|Able to input/edit|FAIL|
|Price  with string set |only#0798|Able to input/edit|FAIL|
|Price  with no input ||Throw error message|PASS|
|Price  with only numerical |45|Able to input/edit|PASS|

_**UC06: Custom Travel Packages**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC06 | **Use Case Name** | Travel Packages |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Custom Travel Packages window |  |
| **Description** |  |  The user enters the Travelpackagename, FlightID, HotelID, ActivitiesID, Source, Destination, No. of Days, and Total Price is assumed valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|Add travel package button clicked ||Able to add input/edit new package|PASS|
|Travelpackagename with only letters |Dubai|Able to input/edit|PASS||
|Travelpackagename with special character |Dubai@|Able to input/edit|FAIL|
|Travelpackagename with alphanumerical |Dubai12313|Able to input/edit|FAIL|
|no input Travelpackagename ||Able to input/edit|FAIL|
|FlightID without input  ||Throw error message|PASS|
|FlightID with only number drop-down |3|Able to edit|PASS|
|HotelID without input  ||Throw error message|PASS|
|HotelID with only number drop-down |3|Able to edit|PASS|
|ActivitiesID without input  ||Throw error message|PASS|
|ActivitiesID with only number drop-down |3|Able to edit|PASS|
|Source name with only letters |Montreal|Able to input/edit|PASS||
|Source name with special character |Montreal@|Able to input/edit|FAIL|
|Source name with alphanumerical |Montreal12313|Able to input/edit|FAIL|
|no input Source name ||Able to input/edit|FAIL|
|Destination name with only letters |Dubai|Able to input/edit|PASS||
|Destination name with special character |Dubai@|Able to input/edit|FAIL|
|Destination name with alphanumerical |Dubai12313|Able to input/edit|FAIL|
|no input Destination name ||Able to input/edit|FAIL|
|Total Price with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|Total Price with string set |Saravanan#0798|Able to input/edit|FAIL|
|Total Price with no input ||Throw error message|PASS|
|Total Price with only numerical |7982|Able to input/edit|PASS|
|No. of Days with alphanumerical set |Saravanan0798|Able to input/edit|FAIL|
|No. of Days with string set |Saravanan#0798|Able to input/edit|FAIL|
|No. of Days with no input ||Throw error message|PASS|
|No. of Days with only numerical |68|Able to input/edit|PASS|
|Save edit action button clicked ||Able to save new package|PASS||

_**UC06: Book/Cancel Travel Packages**_

|  |  |  |  |
|-----------------|-----------------|-----------------|-----------------|
| **Belongs To** | UC06 | **Use Case Name** | Travel Packages |
| **Developer(s)** | Visnu, Hani, Sunitha, Basu, Pradheep | **Tester(s) Name** | Visnu |
| **Test Environment** |  | localhost | |
| **Dependencies** |  | Internet Connection |  |
|                 |                 | In the Booking window |  |
| **Description** |  |  The user enters/clicks the selected package with the departure date and saving being valid.|  |
| **Inputs** | **Values** | **Expected Output** | **Results** |
|View of all travel packages and custom packages ||Able to add view newly added package|PASS|
|Input a departure date for the travel package ||Able to input date for package|PASS|
|Select the input departure date for the travel package ||Able to select date for package|PASS|
|Book button for the selected departure date in the travel package is clicked||Able to save/book for selected package|PASS|
|Cancel button for the selected departure date in the travel package is clicked||Able to cancel the booking for booked package|PASS|
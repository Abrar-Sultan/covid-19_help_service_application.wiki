Use Case details

Title: Check Symptoms online<br/>
Actor: User<br/>
Scenario:<br/>
       1.User has to answer some questions in "YES/NO" format regarding Covid-19 symptoms.<br/>
       2.If the symptoms matches Covid-19 symptoms the system will alert the user and will suggest to order Covid-19 test online.<br/>
       3.If the symptoms doesn’t match, the system will notify the user that his/her symptoms doesn’t match with Covid-19 symptoms but if he/she has 
         doubt then he/she can order Covid-19 test online at home .<br/>


Exception:<br/>
       1.Too many server request is not controllable for the server.<br/>
       2.Too much user at a same time can cause server traffic.<br/>
       3.User Input error.<br/>

Precondition:<br/>
	1. Users can read and write English.<br/>
        2. Users have devices that support internet service.<br/>
        3. Users have internet connection.<br/>
        4. Users are familiar with web browsing and can interact with website.<br/>
Postcondition:<br/>
        1.Successful: User can get the result of the symptoms check.<br/>
        2.Unsuccessful: User can’t get the result and showing error message and ask for try again.<br/>
        3.Exception : Stay in the same page if possible.<br/>



Title:  Order Covid-19 test in home. <br/> 
Actor: User<br/>
Scenario:<br/>
      1.User has to put patients name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address.<br/>
      2.User have to choose an available service provider for sample collection.<br/>
      3.User have put date and time to fix an appointment.<br/>
      4.User will get the test result as email and mobile text.<br/>
      5.If the test result is positive the system will suggest the user to contact with doctor immediately and will show hospital suggestions 
         with available bed for Covid-19 patient.<br/>
      6.If the test result is negative the system will suggest the user to stay at home and maintain the health hygiene’s.<br/>

Exception:<br/>
        1.Too many server request is not controllable for the server.<br/>
        2.Too much user at a same time can cause server traffic.<br/>
        3.User Input error.<br/>

Precondition:<br/>
	1. Users can read and write English.<br/>
        2. Users have devices that support internet service.<br/>
        3. Users have internet connection.<br/>
        4. Users are familiar with web browsing and can interact with website.<br/>
        5.User has register on the system.<br/>
        6.User have to logged into the system for order test from home.<br/>

Postcondition:<br/>
         1.Successful: User can order for test from home successfully.<br/>
         2.Unsuccessful: Due to server problem user can’t order for test from home. User can see an error message and system are asking for try 
           again.<br/>
         3.Exception : Stay in the same page if possible.<br/>



Title: Plasma Service<br/>
Actor:  User<br/>
Scenario:<br/>
       1.User has to choose between donate or request option.<br/>
       2.User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location to 
         request or donate plasma.<br/>
       3.User can view plasma request list if he/she wants to donate.<br/>
       4.User can search for plasma by blood group to check it’s available or not.<br/>
Exception:<br/>
       1.Too many server request is not controllable for the server.<br/>
       2.Too much user at a same time can cause server traffic.<br/>
       3.User Input error.<br/>

Precondition:<br/>
	
      1. Users have devices that support internet service.<br/>
      2. Users have internet connection.<br/>
      3. Users are familiar with web browsing and can interact with website.<br/>
      4.User has register on the system.
      5.User have to logged into the system for request or donate plasma.

Postcondition:
        1.Successful: User can request or donate  plasma successfully.
        2.Unsuccessful: Due to server problem user can’t request or donate plasma. User can see an error message and system are asking for try 
          again.
        3.Exception : Stay in the same page if possible.





Title: Search similar medicine 
Actor: User 
Scenario:
       1.User have to put the medicine generic name to search for similar medicine brands.
       2.User can also search by medicine name.
       3.User can view the medicine indication.
       4.User can view the medicine price.

Exception:
        1.Too many server request is not controllable for the server.
        2.Too much user at a same time can cause server traffic.
        3.User Input error.

Precondition:
         1. Users have devices that support internet service.
         2. Users have internet connection.
         3. Users are familiar with web browsing and can interact with website.
         4.User has to register on the system.
         5.User have to logged into the system for search similar medicine.

Postcondition:
          1.Successful: User can search similar medicine successfully.
          2.Unsuccessful: Due to server problem and database error user can’t find the similar medicine. User can see an error message and system are 
            asking for try again.
          3.Exception : Stay in the same page if possible.




Title: Consult with doctor
Actor: User
Scenario:
        1.User have put their name, age, email id and type of emergency to request an appointment.
        2.User will be given a online meeting link if their request is accepted.
        3.User can share their medical history in message.
        4.User have to wait if all doctors are busy.

Exception:
       1.Too many server request is not controllable for the server.
       2.Too much user at a same time can cause server traffic.
       3.User Input error.

Precondition:
         1. Users have devices that support internet service.
         2. Users have internet connection.
         3. Users are familiar with web browsing and can interact with website.
         4.User has to register on the system.
         5.User have to logged into the system for consult with doctor.

Postcondition:
         1.Successful: User can consult with doctor from home successfully.
         2.Unsuccessful: Due to server problem and doctors avaibility, user can’t consult with doctor from home. User can see an error message and system 
           are asking for try again.
         3.Exception : Stay in the same page if possible.





Title: Provide emergency service 
Actor:  Hospital
Scenario: 
        1. Hospital service provider can view request list with client needs of ambulance or oxygen service.
        2. Hospital service provider can accept their ambulance or oxygen service request.
        3. Hospital service provider can contact with their client
Exception:
        1.Too many server request is not controllable for the server.
        2.Too much user at a same time can cause server traffic.
Precondition:
	1. Hospital have to register to the system
        2. Hospital have to logged into their account to receive the service request.
        3. Hospital have to accept the request & provide the service.

Postcondition:
        1.Successful: Hospital can get the emergency service request and provide it successfully.
        2.Unsuccessful: Hospital can’t get the request for server problem . User can see an error message and ask for try again.
        3.Exception : Stay in the same page if possible.



Title: Write and Read Blog

Actor: User

Scenario:
	1. Users have two options: they can share their Covid-19 story or can read others.
	2. Users have to put their information in the blank box.
	3. Anyone can comment on their story.

Exception:
	1. Loading too many user stories can cause server traffic.
 	2. Handling too many users requests at the same time can slow down server.

Precondition:
	1. Users have a device with internet connectivity.
	2. Users are familiar with web browsing.
	3. Users are registered.
	4. Users are logged in.

Postcondition:
	1. Successful: Users can create or read the blogs.
        2. Unsuccessful: Due to server error or heavy traffic, users can’t open the blogs and unable to create new blogs.
	3. Exception: Stay in the same page if possible.





Title: Get Emergency Services

Actor: User

Scenario:
        1. User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number and house address to request 
           an ambulance service or oxygen service.
	2. User have to select which service he/she needed (ambulance / oxygen).
	3. User will be able to see if ambulance or oxygen service is available or not.
	4. User can view ambulance or oxygen service details.
	5. User can call for reserve an ambulance service or oxygen service

Exception:
        1.Handling too many users requests at the same time can slow down server.

Precondition:
	1. Users have a device with internet connectivity.
	2. Users are familiar with web browsing.
	3. Users are registered.
	4. Users are logged in.
	5. Users have the service providers contact number.

Postcondition:
	1. Successful: Users can get the emergency services.
        2. Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
	3. Exception: Stay in the same page if possible.



Title: Reserve Hospital Facilities

Actor: User

Scenario:
        1. User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate
	   number, contact number, email id to book ICU or hospital bed.
	2. User can view the list of hospitals which has available bed for Covid-19 patient.
	3. User can get direction to the hospital.
	4. User will get a pop up for ambulance service.

Exception:
        1.Handling too many users requests at the same time can slow down server.

Precondition:
	1. Users have a device with internet connectivity.
	2. Users are familiar with web browsing.
	3. Users are registered.
	4. Users are logged in.
	5. Users have the service providers contact number.

Postcondition:
	1. Successful: Users can reserve hospital bed or ICU.
        2. Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.  Users can get an error message asking to try 
           again in some time.
	3. Exception: Stay in the same page if possible.




Title: Provide Covid-19 Test Result

Actor: Hospital

Scenario:
	1. Hospital service providers can show show users test results.
	2. Hospital service providers can guide users.

Exception:
        1.Handling frequent data requests can slow down the server.

Precondition:
	1. Hospitals have a device with internet connectivity.
	2. Hospitals are registered.
	3. Hospitals are logged in.
	4. Hospitals have the users samples.

Postcondition:
	1. Successful: Hospital can show users test results.
        2. Unsuccessful: Due to network error or heavy traffic, hospitals can’t show the users results.   	
	3. Exception: Stay in the same page if possible.




Title: Consult With Patients

Actor: Doctor

Scenario:
        1. Doctors can view request list with type of emergency to choose which patient to consult first.
	2. Doctors can confirm any request considering the type of emergency.
	3. Doctors can send prescription as message.

Exception:
        1.Handling frequent data requests can slow down server.

Precondition:
	1. Doctors have a device with internet connectivity. 
	2. Doctors are registered.
	3. Doctors are logged in.
	4. Hospitals have the patients information.

Postcondition:
	1. Successful: Doctors can consult with patients.
        2. Unsuccessful: Due to network error or internet connectivity, doctors can’t consult with the patients. 	
	3. Exception: Stay in the same page if possible.



Title: Login

Actor: Doctor, User, Hospital

Scenario:
	1. Doctor can view the login page.
	2. Users can view the login page.
	3. Hospitals can view the login page.

Exception:
        1.Handling unregistered users & redirecting them to register page.

Precondition:
	1. Doctors have a device with internet connectivity.
	2. Users have a device with internet connectivity.
	3. Hospitals have a device with internet connectivity.
	4. Doctors are registered.
	5. Users are registered.
	6. Hospitals are registered.

Postcondition:
	1. Successful: Doctors, Users, Hospital login to the site.
        2. Unsuccessful: Due to network error or internet connectivity, users, doctors, hospitals are unable to log in.
	3. Exception: Redirect the unregistered users to the register page.
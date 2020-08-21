# Use Case details

### Title: Check Symptoms online
**Actor:** User <br/>
**Scenario:** 
1. User has to answer some questions in "YES/NO" format regarding Covid-19 symptoms.
1. If the symptoms matches Covid-19 symptoms the system will alert the user and will suggest to order Covid-19 test online.
1. If the symptoms doesn’t match, the system will notify the user that his/her symptoms doesn’t match with Covid-19 symptoms but if he/she has            
doubt then he/she can order Covid-19 test online at home.


**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users can read and write English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.

**Post condition:**
1. Successful: User can get the result of the symptoms check.
1. Unsuccessful: User can’t get the result and showing error message and ask for try again.
1. Exception : Stay in the same page if possible.


### Title:  Order Covid-19 test in home.
**Actor:** User <br/>
**Scenario:** 
1. User has to put patients name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address.
1. User have to choose an available service provider for sample collection.
1. User have put date and time to fix an appointment.
1. User will get the test result as email and mobile text.
1. If the test result is positive the system will suggest the user to contact with doctor immediately and will show hospital suggestions with available bed for Covid-19 patient.
1. If the test result is negative the system will suggest the user to stay at home and maintain the health hygiene’s.

**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users can read and write English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.
1. User has register on the system.
1. User have to logged into the system for order test from home.

**Postcondition:**
1. Successful: User can order for test from home successfully.
1. Unsuccessful: Due to server problem user can’t order for test from home. User can see an error message and system are asking for try again.
1. Exception : Stay in the same page if possible.



### Title: Plasma Service.
**Actor:** User <br/>
**Scenario:**
1. User has to choose between donate or request option.
1. User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location to request or donate plasma.
1. User can view plasma request list if he/she wants to donate.
1. User can search for plasma by blood group to check it’s available or not.
**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
	
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.
1. User has register on the system.
1. User have to logged into the system for request or donate plasma.

**Postcondition:**
1. Successful: User can request or donate  plasma successfully.
1. Unsuccessful: Due to server problem user can’t request or donate plasma. User can see an error message and system are asking for try again.
1. Exception : Stay in the same page if possible.


### Title: Search similar medicine 
**Actor:** User <br/>
**Scenario:**
1. User have to put the medicine generic name to search for similar medicine brands.
1. User can also search by medicine name.
1. User can view the medicine indication.
1. User can view the medicine price.

**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.
1. User has to register on the system.
1. User have to logged into the system for search similar medicine.

**Postcondition:**
1. Successful: User can search similar medicine successfully.
1. Unsuccessful: Due to server problem and database error user can’t find the similar medicine. User can see an error message and system are asking for try again.
1. Exception : Stay in the same page if possible.




### Title: Consult with doctor
**Actor:** User <br/>
**Scenario:**
1. User have put their name, age, email id and type of emergency to request an appointment.
1. User will be given a online meeting link if their request is accepted.
1. User can share their medical history in message.
1. User have to wait if all doctors are busy.

**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.
1. User has to register on the system.
1. User have to logged into the system for consult with doctor.

**Postcondition:**
1. Successful: User can consult with doctor from home successfully.
1. Unsuccessful: Due to server problem and doctors avaibility, user can’t consult with doctor from home. User can see an error message and system are asking for try again.
1. Exception : Stay in the same page if possible.





### Title: Provide emergency service 
**Actor:** Hospital <br/>
**Scenario:**
1. Hospital service provider can view request list with client needs of ambulance or oxygen service.
1. Hospital service provider can accept their ambulance or oxygen service request.
1. Hospital service provider can contact with their client
**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
**Precondition:**
1. Hospital have to register to the system
1. Hospital have to logged into their account to receive the service request.
1. Hospital have to accept the request & provide the service.

**Postcondition:**
1. Successful: Hospital can get the emergency service request and provide it successfully.
1. Unsuccessful: Hospital can’t get the request for server problem . User can see an error message and ask for try again.
1. Exception : Stay in the same page if possible.



### Title: Write and Read Blog
**Actor:** User <br/>
**Scenario:**
1. Users have two options: they can share their Covid-19 story or can read others.
1. Users have to put their information in the blank box.
1. Anyone can comment on their story.

**Exception:**
1. Loading too many user stories can cause server traffic.
1. Handling too many users requests at the same time can slow down server.

**Precondition:**
1. Users have a device with internet connectivity.
1. Users are familiar with web browsing.
1. Users are registered.
1. Users are logged in.

**Postcondition:**
1. Successful: Users can create or read the blogs.
1. Unsuccessful: Due to server error or heavy traffic, users can’t open the blogs and unable to create new blogs.
1. Exception: Stay in the same page if possible.



### Title: Get Emergency Services
**Actor:** User <br/>

**Scenario:**
1. User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number and house address to request an ambulance service or oxygen service.
1. User have to select which service he/she needed (ambulance / oxygen).
1. User will be able to see if ambulance or oxygen service is available or not.
1. User can view ambulance or oxygen service details.
1. User can call for reserve an ambulance service or oxygen service

**Exception:**
1. Handling too many users requests at the same time can slow down server.

**Precondition:**
1. Users have a device with internet connectivity.
1. Users are familiar with web browsing.
1. Users are registered.
1. Users are logged in.
1. Users have the service providers contact number.

**Postcondition:**
1. Successful: Users can get the emergency services.
1. Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
1. Exception: Stay in the same page if possible.



### Title: Reserve Hospital Facilities
**Actor:** User <br/>

**Scenario:**
1. User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id to book ICU or hospital bed.
1. User can view the list of hospitals which has available bed for Covid-19 patient.
1. User can get direction to the hospital.
1. User will get a pop up for ambulance service.

**Exception:**
1. Handling too many users requests at the same time can slow down server.

**Precondition:**
1. Users have a device with internet connectivity.
1. Users are familiar with web browsing.
1. Users are registered.
1. Users are logged in.
1. Users have the service providers contact number.

**Postcondition:**
1. Successful: Users can reserve hospital bed or ICU.
1. Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.  Users can get an error message asking to try again in some time.
1. Exception: Stay in the same page if possible.




### Title: Provide Covid-19 Test Result
**Actor:** Hospital <br/>

**Scenario:**
1. Hospital service providers can show show users test results.
1. Hospital service providers can guide users.

**Exception:**
1. Handling frequent data requests can slow down the server.

**Precondition:**
1. Hospitals have a device with internet connectivity.
1. Hospitals are registered.
1. Hospitals are logged in.
1. Hospitals have the users samples.

**Postcondition:**
1. Successful: Hospital can show users test results.
1. Unsuccessful: Due to network error or heavy traffic, hospitals can’t show the users results.   	
1. Exception: Stay in the same page if possible.




### Title: Consult With Patients
**Actor:** Doctor <br/>

**Scenario:**
1. Doctors can view request list with type of emergency to choose which patient to consult first.
1. Doctors can confirm any request considering the type of emergency.
1. Doctors can send prescription as message.

**Exception:**
1. Handling frequent data requests can slow down server.

**Precondition:**
1. Doctors have a device with internet connectivity. 
1. Doctors are registered.
1. Doctors are logged in.
1. Hospitals have the patients information.

**Postcondition:**
1. Successful: Doctors can consult with patients.
1. Unsuccessful: Due to network error or internet connectivity, doctors can’t consult with the patients. 	
1. Exception: Stay in the same page if possible.



### Title: Login
 **Actor:** Doctor, User, Hospital <br/> 

**Scenario:**
1. Doctor can view the login page.
1. Users can view the login page.
1. Hospitals can view the login page.

**Exception:**
1. Handling unregistered users & redirecting them to register page.

**Precondition:**
1. Doctors have a device with internet connectivity.
1. Users have a device with internet connectivity.
1. Hospitals have a device with internet connectivity.
1. Doctors are registered.
1. Users are registered.
1. Hospitals are registered.

**Postcondition:**
1. Successful: Doctors, Users, Hospital login to the site.
1. Unsuccessful: Due to network error or internet connectivity, users, doctors, hospitals are unable to log in.
1. Exception: Redirect the unregistered users to the register page.
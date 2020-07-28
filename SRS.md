# Software Requirements Specification <br/> for <br/> Covid-19 Help Service Application



**Prepared by**<br/>
Abrar Sultan Hud - 163 1775 042<br/>
Kazi Anik Islam - 163 1699 642<br/>
Md. Shafayet Alam - 163 1740 042<br/>
Md.Al - Amin - 162 0801 042<br/><br/><br/>



**North South University**<br/>
**Software Engineering (CSE - 327)**<br/>
**27 July 2020**




# Revision History

|Revision  |Date   |Author(s)   |Description   |
|---|---|---|---|
|1.0 |22.07.2020   |Abrar Sultan Hud   |   |
|2.0 |24.07.2020   |Kazi Anik Islam    |   |
|3.0 |25.07.2020   |Md. Shafayet Alam  |   |
|4.0 |26.07.2020   |Md. Al - Amin      |   |

# Chapter 1
## Introduction
At present the whole world is suffering from a pandemic "Covid-19" virus. As it’s spreading rapidly and their is no cure people are getting affected just by coming in contact with other people who are affected and it’s increasing exponentially. As a result providing medical care has became very difficult specially in a country like Bangladesh. If some of this medical services could be provided online this will decrease the suffering for Covid-19 patient/Candidate for medical attention.

### 1.1 Purpose
To Create a "Covid-19 Help Service" Web Application that provides the ability to check Covid-19 symptoms, order Covid-19 test at home, find hospitals, reserve hospital bed, request or donate plasma, Share personal experiences in a forum, seek urgent consultation with doctor and get other emergency medical services like ambulance and oxygen supply for the people who are affected with Covid-19 or their relatives or the people who in need of
urgent medical support due to Covid-19. And also create a platform for different kinds of service providers such as doctors, hospitals, ambulance and oxygen. so that, they can help those people in need.

### 1.2 Intended Audience
* Developers
* Project Testers
* Marketing Department

### 1.3 Intended Use
* **Developers:** <br/>
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

* **Project Testers:** <br/>
Testers can use this SRS to test the software as per requirements. This will make the testing more organised as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

* **Marketing Department:** <br/>
Marketing department can use this SRS to get an idea about what they are going to promote and what
are the features of this project and how this features will help the clients or users.

### 1.4 Product Scope
Basically this web based application is for Covid-19 patients or people who have the symptoms. This is a completely new application that we will built from scratch which will contain some features and will ease up the sufferings that Covid-19 patients or people who will get services for Covid-19 are facing.<br/>

Benefits of this web application:
1. user can order Covid-19 test in home.
1. user can compare their illness symptoms with Covid-19 symptoms to get an idea.
1. user can get emergency ambulance or oxygen service.
1. user can get emergency plasma request or donation service.
1. user can reserve ICU or hospital bed online.
1. user can make conversation with Doctor as form.
1. user can share there Covid-19 experience and also can read others.
1. user can search for alternative medicine brands for similar medicine.
1. service providers can also use this application to update their information and services.

Objective of our web application is to:
1. Give online health service to Covid-19 patient.
1. Give online health advice to Covid-19 patients.

Goals:
1. Our goal is to ensure that, no-one would die for want of a health service.
1. we are providing online service so that user can take instant health care.
1. User can take health tips from online Doctors that would save their time.

### 1.5 Risk Definition
1. For unstable network connection, conversation between User and doctor can be disrupted.
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.


# Chapter 2
## Overall Description
We are going to build a web based application that will provide very useful medical services to the users who are basically Covid-19 patients or people might have Covid-19. It will be a common platform for service takers (Covid-19 patient or candidate) and service provider (doctors, hospitals, ambulance and oxygen providers). This is completely a new product and we are going to built it from scratch.

### 2.1 User Classes and Characteristics
This web based application helps Covid-19 patients or who have the symptoms.Those who are affected by Covid-19 they can take proper guidelines from this application.This application is user friendly so anyone can use this application for their emergency situation.
* user can be a Covid-19 patient.
* user can be any sick people.
* user can be a doctor.
* user can be emergency help service provider such as hospital, ambulance and oxygen provider.

### 2.2 User Needs
Covid-19 patients will be using this application for their emergency situation. If they need online consultancy with doctor, emergency oxygen service, emergency ambulance service, emergency plasma service they will find this services from using this software.Also they need to know how to prevent this virus.If they need to test Covid-19 then they can request online for test at home. Those who have the symptoms they can order online for test.The medical team will go home and collect their samples. On the other hand, doctors, hospital stuff and emergency service providers will be able to communicate with the users using this application.

### 2.3 Operating Environment
Operating environment for the Covid-19 help service is as listed below:
* Operating system: Any kind of OS which supports browsing.
* Database: SQLite.
* Platform: Python, Django Framework.

### 2.4 Constraints
* We have to develop the application in Python language.
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months.

### 2.5 Assumptions
* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection .
* Users are familiar with web browsing and can interact with website

# Chapter 3
## Requirements

### 3.1 Functional Requirements
1. **As a user** <br/>
**I want to** compare my illness symptoms with Covid-19 symptoms online to get an idea about my symptoms <br/>
**so that,** I can decide if I need to get tested for Covid-19 or not.
#### Confirmation
* User has to answer some questions in "YES/NO" format regarding Covid-19 symptoms.
* If the symptoms matches Covid-19 symptoms the system will alert the user and will suggest to order Covid-19 test online.
* If the symptoms doesn’t match, the system will notify the user that his/her symptoms doesn’t match with Covid-19 symptoms but if he/she has doubt then he/she can order Covid-19 test online at home .
2.  **As a user** <br/>
**I want to** order Covid-19 test in home <br/>
**so that,** I can get tested without any hassle. 
#### Confirmation
* User has to put patients name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address.
* User have to choose an available service provider for sample collection.
* User have put date and time to fix an appointment.
* User will get the test result as email and mobile text.
* If the test result is positive the system will suggest the user to contact with doctor immediately and will show hospital suggestions with available bed for Covid-19 patient.
* If the test result is negative the system will suggest the user to stay at home and maintain the health hygiene’s.
3. **As a user** <br/>
**I want to** donate or request, for plasma <br/>
**so that,** I can donate or get plasma in case of emergency.
#### Confirmation
* User has to choose between donate or request option.
* User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location to request or donate plasma.
* User can view plasma request list if he/she wants to donate.
* User can search for plasma by blood group to check it’s available or not.
4. **As a user** <br/>
**I want to** Share my Covid-19 experience <br/>
**so that,** I can motivate or help people to survive through this difficult time.
#### Confirmation
* User have two options: they can share their Covid-19 story or can read others.
* Users have to put their information in the blank box.
* Anyone can comment on their story.
5. **As a user**<br/>
**I want to** reserve ICU or hospital bed <br/>
**so that,** I can get immediate medical attention in case of emergency.
#### Confirmation
* User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id to book ICU or hospital bed.
* User can view the list of hospitals which has available bed for Covid-19 patient.
* User can get direction to the hospital.
* User will get a pop up for ambulance service.
6. **As a user** <br/>
**I want to** be able to consult a doctor in case of an emergency <br/>
**so that,** I can get proper guidance.
#### Confirmation
* User have put their name, age, email id and type of emergency to request an appointment.
* User will be given a online meeting link if their request is accepted.
* User can share their medical history in message.
* User have to wait if all doctors are busy.
7. **As a user** <br/>
**I want to** get emergency services such as ambulance services or oxygen delivery at home <br/>
**so that,** I can get immediate transportation service to hospital or get oxygen service in home.
#### Confirmation
* User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number and house address to request an ambulance service or oxygen service.
* User have to select which service he/she needed (ambulance / oxygen).
* User will be able to see if ambulance or oxygen service is available or not.
* User can view ambulance or oxygen service details.
* User can call for reserve an ambulance service or oxygen service .
8. **As a user** <br/>
**I want to** search similar medicine <br/>
**so that,** I can get alternative medicine if prescribed one is not found.
#### Confirmation
* User have to put the medicine generic name to search for similar medicine brands.
* User can also search by medicine name.
* User can view the medicine indication.
* User can view the medicine price.
9. **As a doctor** <br/>
**I want to** consult with my patients and prescribe them medicine if needed <br/>
**so that,** patients can get necessary treatments. 
#### Confirmation
* Doctors can view request list with type of emergency to choose which patient to consult first.
* Doctors can confirm any request considering the type of emergency.
* Doctors can send prescription as message.
10. **As a hospital stuff** <br/>
**I want to** provide ICU, hospital bed, plasma <br/>
**so that,** patients can get admit into hospital and also get plasma for treatment.
#### Confirmation
* Hospital authority will update their available bed and ICU list.
* Hospital authority will update their available plasma donor list.
11. **As a emergency service provider**<br/>
**I want to** provide ambulance and oxygen service to patients <br/>
**so that,** I can help people in need.
#### Confirmation
* Service provider can view request list with client needs of ambulance or oxygen service.
* Service provider can accept their ambulance or oxygen service request.
* Service provider can contact with their client

### 3.2 Non Functional Requirements
**Performance Requirements:** <br/>
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**
* System will use secure database.
* Normal users can just read or write information but they can not edit or modify existing information.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users.


# Appendix A
## Glossary
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. <br/>

**ICU:** An intensive care unit (ICU), also known as an intensive therapy unit or intensive treatment unit (ITU) is a special department of a hospital or health care facility that provides intensive treatment medicine. <br/>

**NID:** The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.



[SRS PDF](https://drive.google.com/file/d/1EYPLtJ82N7kk0DWAyqF_iAP86A1OXQiX/view?usp=sharing)







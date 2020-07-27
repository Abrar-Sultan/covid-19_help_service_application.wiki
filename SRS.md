<p class="has-line-data" data-line-start="0" data-line-end="74">Software Requirements Specification<br>
for<br>
Covid-19 Help Service Application<br>
Prepared by<br>
Abrar Sultan Hud - 163 1775 042<br>
Kazi Anik Islam - 163 1699 642<br>
Md. Shafayet Alam - 163 1740 042<br>
<a href="http://Md.Al">Md.Al</a> - Amin - 162 0801 042<br>
North South University<br>
Software Engineering (CSE - 327)<br>
27 July 2020<br>
i<br>
Contents<br>
Revision History 1<br>
1 Introduction 2<br>
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2<br>
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2<br>
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2<br>
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3<br>
1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3<br>
2 Overall Description 4<br>
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4<br>
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4<br>
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4<br>
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5<br>
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5<br>
3 Requirements 6<br>
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6<br>
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8<br>
Appendices 9<br>
A Glossary 10<br>
1<br>
Revision History<br>
Revision Date Author(s) Description<br>
1.0 22.07.2020 Abrar Sultan Hud<br>
2.0 24.07.2020 Kazi Anik Islam<br>
3.0 25.07.2020 Md. Shafayet Alam<br>
4.0 26.07.2020 Md. Al - Amin<br>
2<br>
Chapter 1<br>
Introduction<br>
At present the whole world is suffering from a pandemic “Covid-19” virus. As it’s spreading rapidly and their<br>
is no cure people are getting affected just by coming in contact with other people who are affected and it’s<br>
increasing exponentially. As a result providing medical care has became very difficult specially in a country<br>
like Bangladesh. If some of this medical services could be provided online this will decrease the suffering for<br>
Covid-19 patient/Candidate for medical attention.<br>
1.1 Purpose<br>
To Create a “Covid-19 Help Service” Web Application that provides the ability to check Covid-19 symptoms,<br>
order Covid-19 test at home, find hospitals, reserve hospital bed, get plasma, Share personal experiences in<br>
a forum, seek urgent consultation with doctor and get other emergency medical services like Ambulance and<br>
oxygen supply for the people who are affected with Covid-19 or their relatives or the people who in need of<br>
urgent medical support due to Covid-19. And also create a platform for different kinds of service providers<br>
such as doctors, hospitals, ambulance and oxygen. so that, they can help those people in need.<br>
1.2 Intended Audience<br>
• Developers<br>
• Project Testers<br>
• Marketing Department<br>
1.3 Intended Use<br>
• Developers:<br>
Developers can use this SRS to easily understand what’s the project about, which part they should focus<br>
more, which part to improve, find if there is any scope to add new features or function for any upgrade.<br>
• Project Testers:<br>
Testers can use this SRS to test the software as per requirements. This will make the testing more<br>
organised as from SRS testers can easily get the idea where to look and what error or bug they should<br>
be looking for.<br>
• Marketing Department:<br>
Marketing department can use this SRS to get an idea about what they are going to promote and what<br>
are the features of this project and how this features will help the clients or users.<br>
Chapter 1: Introduction 3<br>
1.4 Product Scope<br>
Basically this web based application is for Covid-19 patients or people who have the symptoms. This is a<br>
completely new application that we will built from scratch which will contain some features and will ease up<br>
the sufferings that Covid-19 patients or people who will get services for Covid-19 are facing.<br>
Benefits of this web application:</p>
<ol>
<li class="has-line-data" data-line-start="74" data-line-end="75">user can order Covid-19 test in home.</li>
<li class="has-line-data" data-line-start="75" data-line-end="76">user can compare their illness symptoms with Covid-19 symptoms to get an idea.</li>
<li class="has-line-data" data-line-start="76" data-line-end="77">user can get emergency ambulance or oxygen service.</li>
<li class="has-line-data" data-line-start="77" data-line-end="78">user can get emergency plasma request or donation service.</li>
<li class="has-line-data" data-line-start="78" data-line-end="79">user can reserve ICU or hospital bed online.</li>
<li class="has-line-data" data-line-start="79" data-line-end="80">user can make conversation with Doctor as form.</li>
<li class="has-line-data" data-line-start="80" data-line-end="81">user can share there Covid-19 experience and also can read others.</li>
<li class="has-line-data" data-line-start="81" data-line-end="83">user can search for alternative medicine brands for similar medicine.<br>
Objective of our web application is to:</li>
<li class="has-line-data" data-line-start="83" data-line-end="84">Give online health service to Covid-19 patient.</li>
<li class="has-line-data" data-line-start="84" data-line-end="86">Give online health advice to Covid-19 patients.<br>
Goals:</li>
<li class="has-line-data" data-line-start="86" data-line-end="87">Our goal is to ensure that, no-one would die for want of a health service.</li>
<li class="has-line-data" data-line-start="87" data-line-end="88">we are providing online service so that user can take instant health care.</li>
<li class="has-line-data" data-line-start="88" data-line-end="90">User can take health tips from online Doctors that would save their time.<br>
1.5 Risk Definition</li>
<li class="has-line-data" data-line-start="90" data-line-end="91">For unstable network connection, conversation between User and doctor can be disrupted.</li>
<li class="has-line-data" data-line-start="91" data-line-end="92">Too many server request is not controllable for the server.</li>
<li class="has-line-data" data-line-start="92" data-line-end="134">Too much user at a same time can cause server traffic.<br>
4<br>
Chapter 2<br>
Overall Description<br>
We are going to build a web based application that will provide very useful medical services to the users who<br>
are basically Covid-19 patients or people might have Covid-19. It will be a common platform for service takers<br>
(Covid-19 patient or candidate) and service provider (doctors, hospitals, ambulance and oxygen providers).<br>
This is completely a new product and we are going to built it from scratch.<br>
2.1 User Classes and Characteristics<br>
This web based application helps Covid-19 patients or who have the symptoms.Those who are affected by<br>
Covid-19 they can take proper guidelines from this application.This application is user friendly so anyone can<br>
use this application for their emergency situation.<br>
• user can be a Covid-19 patient.<br>
• user can be any sick people.<br>
• user can be a doctor.<br>
• user can be emergency help service provider such as hospital, ambulance and oxygen provider.<br>
2.2 User Needs<br>
Covid-19 patients will be using this application for their emergency situation. If they need online consultancy<br>
with doctor, emergency oxygen service, emergency ambulance service, emergency plasma service they will find<br>
this services from using this software.Also they need to know how to prevent this virus.If they need to test<br>
Covid-19 then they can request online for test at home. Those who have the symptoms they can order online<br>
for test.The medical team will go home and collect their samples. On the other hand, doctors, hospital stuff<br>
and emergency service providers will be able to communicate with the users using this application.<br>
2.3 Operating Environment<br>
Operating environment for the Covid-19 help service is as listed below.<br>
• Operating system: Any kind of OS which supports browsing.<br>
• Database: SQLite.<br>
• Platform: Python, Django Framework.<br>
Chapter 2: Overall Description 5<br>
2.4 Constraints<br>
• We have to develop the application in Python language.<br>
• The developed system must work in the client’s operating environment, which is Windows.<br>
• We have to finish the project within 2 months.<br>
2.5 Assumptions<br>
• Users can read and write English.<br>
• Users have devices that support internet service.<br>
• Users have internet connection .<br>
• Users are familiar with web browsing and can interact with website.<br>
6<br>
Chapter 3<br>
Requirements<br>
3.1 Functional Requirements</li>
<li class="has-line-data" data-line-start="134" data-line-end="145">As a user<br>
I want to compare my illness symptoms with Covid-19 symptoms online to get an idea about my<br>
symptoms<br>
so that, I can decide if I need to get tested for Covid-19 or not.<br>
Confirmation<br>
• User has to ans some questions in “YES/NO” format regarding Covid-19 symptoms.<br>
• If the symptoms matches Covid-19 symptoms the system will alert the user and will suggest to<br>
order Covid-19 test online.<br>
• If the symptoms doesn’t match, the system will notify the user that his/her symptoms doesn’t<br>
match with Covid-19 symptoms but if he/she has doubt then he/she can order Covid-19 test online<br>
at home .</li>
<li class="has-line-data" data-line-start="145" data-line-end="157">As a user<br>
I want to order Covid-19 test in home<br>
so that, I can get tested without any hassle.<br>
Confirmation<br>
• User has to put patients name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address.<br>
• User have to choose an available service provider for sample collection.<br>
• User have put date and time to fix an appointment.<br>
• User will get the test result as email and mobile text.<br>
• If the test result is positive the system will suggest the user to contact with doctor immediately and<br>
will show hospital suggestions with available bed for Covid-19 patient.<br>
• If the test result is negative the system will suggest the user to stay at home and maintain the<br>
health hygiene’s.</li>
<li class="has-line-data" data-line-start="157" data-line-end="166">As a user<br>
I want to donate, request, search for plasma<br>
so that, I can donate or get plasma in case of emergency.<br>
Confirmation<br>
• User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate<br>
number, contact number, email id and location to request or donate plasma.<br>
• User can view plasma request list if he/she wants to donate.<br>
Chapter 3: Requirements 7<br>
• User can search for plasma by blood group to check it’s available or not.</li>
<li class="has-line-data" data-line-start="166" data-line-end="173">As a user<br>
I want to Share my Covid-19 experience<br>
so that, I can motivate or help people to survive through this experience.<br>
Confirmation<br>
• User have two options: they can share their Covid-19 story or can read others.<br>
• Users have to put their information in the blank box.<br>
• Anyone can comment on their story.</li>
<li class="has-line-data" data-line-start="173" data-line-end="182">As a user<br>
I want to reserve ICU or hospital bed<br>
so that, I can get immediate medical attention in case of emergency.<br>
Confirmation<br>
• User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate<br>
number, contact number, email id to book ICU or hospital bed.<br>
• User can view the list of hospitals which has available bed for Covid-19 patient.<br>
• User can get direction to the hospital.<br>
• User will get a pop up for ambulance service.</li>
<li class="has-line-data" data-line-start="182" data-line-end="190">As a user<br>
I want to be able to consult a doctor in case of an emergency<br>
so that, I can get proper guidance.<br>
Confirmation<br>
• User have put their name, age, email id and type of emergency to request an appointment.<br>
• User will be given a online meeting link if their request is accepted.<br>
• User can share their medical history in message.<br>
• User have to wait if all doctors are busy.</li>
<li class="has-line-data" data-line-start="190" data-line-end="200">As a user<br>
I want to get emergency services such as ambulance services or oxygen delivery at home<br>
so that, I can get immediate transportation service to hospital or get oxygen service in home.<br>
Confirmation<br>
• User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate<br>
number, contact number and house address to request an ambulance service or oxygen service.<br>
• User have to select which service he/she needed (ambulance / oxygen).<br>
• User will be able to see if ambulance or oxygen service is available or not.<br>
• User can view ambulance or oxygen service details.<br>
• User can call for reserve an ambulance service or oxygen service .</li>
<li class="has-line-data" data-line-start="200" data-line-end="209">As a user<br>
I want to search similar medicine<br>
so that, I can get alternative medicine if prescribed one is not found.<br>
Confirmation<br>
• User have to put the medicine generic name to search for similar medicine brands.<br>
• User can also search by medicine name.<br>
• User can view the medicine indication.<br>
• User can view the medicine price.<br>
Chapter 3: Requirements 8</li>
<li class="has-line-data" data-line-start="209" data-line-end="216">As a doctor<br>
I want to consult with my patients and prescribe them medicine if needed<br>
so that, patients can get necessary treatments<br>
Confirmation<br>
• Doctors can view request list with type of emergency to choose which patient to consult first.<br>
• Doctors can confirm any request considering the type of emergency.<br>
• Doctors can send prescription as message.</li>
<li class="has-line-data" data-line-start="216" data-line-end="222">As a hospital stuff<br>
I want to provide ICU, hospital bed, plasma<br>
so that, patients can get admit into hospital and also get plasma for treatment.<br>
Confirmation<br>
• Hospital authority will update their available bed and ICU list.<br>
• Hospital authority will update their available plasma donor list.</li>
<li class="has-line-data" data-line-start="222" data-line-end="257">As a emergency service provider<br>
I want to provide ambulance and oxygen service to patients<br>
so that, I can help people in need.<br>
Confirmation<br>
• Service provider can view request list with client needs of ambulance or oxygen service.<br>
• Service provider can accept their ambulance or oxygen service request.<br>
• Service provider can contact with their client.<br>
3.2 Non Functional Requirements<br>
Performance Requirements:<br>
• The system must not accumulate high numbers of users without any fault.<br>
• Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.<br>
Security Requirements:<br>
• 1. System will use secure database.<br>
• 2. Normal users can just read or write information but they can not edit or modify existing information.<br>
Error Handling:<br>
• 1. OS must handle expected or non-expected errors in ways that prevent loss in information and long<br>
down time period.<br>
Safety Requirements:<br>
• 1. System use must not cause any harm to human users.<br>
Appendices<br>
9<br>
10<br>
Appendix A<br>
Glossary<br>
SRS: A software requirements specification (SRS) is a description of a software system to be developed. The<br>
software requirements specification lays out functional and non-functional requirements, and it may include a<br>
set of use cases that describe user interactions that the software must provide to the user for perfect interaction.<br>
ICU: An intensive care unit (ICU), also known as an intensive therapy unit or intensive treatment unit (ITU)<br>
or critical care unit (CCU), is a special department of a hospital or health care facility that provides intensive<br>
treatment medicine.<br>
NID: The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi<br>
citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi<br>
Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required<br>
by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as<br>
private services, such as opening bank accounts, in Bangladesh.</li>
</ol>
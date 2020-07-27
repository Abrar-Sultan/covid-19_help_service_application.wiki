Introduction}
\label{ch:intro}
At present the whole world is suffering from a pandemic "Covid-19" virus. As it's spreading rapidly and their is no cure people are getting affected just by coming in contact with other people who are affected and it's increasing exponentially. As a result providing medical care has became very difficult specially in a country like Bangladesh. If some of this medical services could be provided online this will decrease the suffering for Covid-19 patient/Candidate for medical attention.   

\section{Purpose }
To Create a "Covid-19 Help Service" Web Application that provides the ability to check Covid-19 symptoms, order Covid-19 test at home, find hospitals, reserve hospital bed, get plasma, Share personal experiences in a forum, seek urgent consultation with doctor and get other emergency medical services like Ambulance and oxygen supply for the people who are affected with Covid-19 or their relatives or the people who in need of urgent medical support due to Covid-19. And also create a platform for different kinds of service providers such as doctors, hospitals, ambulance and oxygen. so that, they can help those people in need.      

\section{Intended Audience}
\begin{itemize}
    \item Developers
    \item Project Testers
    \item Marketing Department
\end{itemize}

\section{Intended Use}
\begin{itemize}
    \item \textbf{Developers:}
    \\ Developers can use this SRS to easily understand what's the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.
    
    \item \textbf{Project Testers:}
    \\ Testers can use this SRS to test the software as per requirements. This will make the testing more organised as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.
    
    \item \textbf{Marketing Department:}
    \\ Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how this features will help the clients or users. 
\end{itemize}

\newpage



\section{Product Scope}
 Basically this web based application is for Covid-19 patients or people who have the symptoms. This is a completely new application that we will built from scratch which will contain some features and will ease up the sufferings that Covid-19 patients or people who will get services for Covid-19 are facing.
 
 
 Benefits of this web application:
 \begin{enumerate}
     \item user can order Covid-19 test in home.
     \item user can compare their illness symptoms with Covid-19 symptoms to get an idea. 
     \item user can get emergency ambulance or oxygen service.
     \item user can get emergency plasma request or donation service.
     \item user can reserve ICU or hospital bed online.
     \item user can make conversation with Doctor as form.
     \item user can share there Covid-19 experience and also can read others.
     \item user can search for alternative medicine brands for similar medicine.  
 \end{enumerate}
 
Objective of our web application is to:
\begin{enumerate}
     \item Give online health service to Covid-19 patient.
     \item Give online health advice to Covid-19 patients.
 \end{enumerate}
 
 Goals:
 \begin{enumerate}
     
     \item Our goal is to ensure that, no-one would die for want of a health service.
     \item we are providing online service so that user can take instant health care.
     \item User can take health tips from online Doctors that would save their time.
     
 \end{enumerate}
\section{Risk Definition}
\begin{enumerate}
    \item For unstable network connection, conversation between User and doctor can be disrupted.
    \item Too many server request is not controllable for the server.
    \item Too much user at a same time can cause server traffic.
\end{enumerate}
\chapter{Overall Description}
\label{Overall Description}
We are going to build a web based application that will provide very useful medical services to the users who are basically Covid-19 patients or people might have Covid-19. It will be a common platform for service takers (Covid-19 patient or candidate) and service provider (doctors, hospitals, ambulance and oxygen providers). This is completely a new product and we are going to built it from scratch. 

\section{User Classes and Characteristics}
This web based application helps Covid-19 patients or who have the symptoms.Those who are affected by Covid-19 they can take proper guidelines from this application.This application is user friendly so anyone can use this application for their emergency situation.
\begin{itemize}
    \item user can be a Covid-19 patient.
    \item user can be any sick people.
    \item user can be a doctor.
    \item user can be emergency help service provider such as hospital, ambulance and oxygen provider.
\end{itemize}
\section{User Needs}
Covid-19 patients will be using this application for their emergency situation. If they need online consultancy with doctor, emergency oxygen service, emergency ambulance service, emergency plasma service they will find this services from using this software.Also they need to know how to prevent this virus.If they need to test Covid-19 then they can request online for test at home. Those who have the symptoms they can order online for test.The medical team will go home and collect their samples. On the other hand, doctors, hospital stuff and emergency service providers will be able to communicate with the users using this application.

\section{Operating Environment}
Operating environment for the Covid-19 help service is as listed below.
\begin{itemize}
    \item Operating system: Any kind of OS which supports browsing.
    \item Database: SQLite.
    \item Platform: Python, Django Framework.

\end{itemize}

\section{Constraints}
\begin{itemize}
    \item We have to develop the application in Python language.
    \item The developed system must work in the client’s operating environment, which is Windows.
    \item We have to finish the project within 2 months.
\end{itemize}

\section{Assumptions}
\begin{itemize}
    
    \item Users can read and write English.
    \item Users have devices that support internet service.
    \item Users have internet connection .
    \item Users are familiar with web browsing and can interact with website.
\end{itemize}

\newpage

\chapter{Requirements}
\label{Requirements}

%\section{User Interfaces}

\section{Functional Requirements}
\begin{enumerate}
 \item \textbf{As a} user \\ \textbf{I want to} compare my illness symptoms with Covid-19 symptoms online to get an idea about my symptoms 
    \\\textbf{so that,} I can decide if I need to get tested for Covid-19 or not.
    \\ \textbf{Confirmation} 
    \begin{itemize}
        \item User has to ans some questions in "YES/NO" format regarding Covid-19 symptoms.
        \item If the symptoms matches Covid-19 symptoms the system will alert the user and will suggest to order Covid-19 test online.
        \item If the symptoms doesn't match, the system will notify the user that his/her symptoms doesn't match with Covid-19 symptoms but if he/she has doubt then he/she can order Covid-19 test online at home .  
    \end{itemize}
     
 \item \textbf{As a} user \\ \textbf{I want to} order Covid-19 test in home 
    \\\textbf{so that,} I can get tested without any hassle.
    \\ \textbf{Confirmation} 
     \begin{itemize}
        \item User has to put patients name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address.
        \item User have to choose an available service provider for sample collection.
        \item User have put date and time to fix an appointment.
        \item User will get the test result as email and mobile text.
        \item If the test result is positive the system will suggest the user to contact with doctor immediately and will show hospital suggestions with available bed for Covid-19 patient.
        \item If the test result is negative the system will suggest the user to stay at home and maintain the health hygiene's.
     \end{itemize}
        
    \item \textbf{As a} user \\ \textbf{I want to} donate, request, search for plasma 
    \\\textbf{so that,} I can donate or get plasma in case of emergency.
    \\ \textbf{Confirmation} 
       \begin{itemize}
          \item User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location to request or donate plasma.  
          \item User can view plasma request list if he/she wants to donate.
          \item User can search for plasma by blood group to check it's available or not.
     \end{itemize}
     
  \item \textbf{As a} user \\ \textbf{I want to} Share my Covid-19 experience 
    \\\textbf{so that,} I can motivate or help people to survive through this experience.
    \\ \textbf{Confirmation} 
       \begin{itemize}
         \item User have two options: they can share their Covid-19 story or can read others.
         \item Users have to put their information in the blank box.
         \item Anyone can comment on their story.
     \end{itemize}
    
    \item \textbf{As a} user \\ \textbf{I want to} reserve ICU or hospital bed
    \\\textbf{so that,} I can get immediate medical attention in case of emergency. 
    \\ \textbf{Confirmation} 
       \begin{itemize}
         \item User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id to book ICU or hospital bed.
         \item User can view the list of hospitals which has available bed for Covid-19 patient.
         \item User can  get direction to the hospital.  
         \item User will get a pop up for ambulance service.
     \end{itemize}
    
    \item \textbf{As a} user \\ \textbf{I want to} be able to consult a doctor in case of an emergency
    \\\textbf{so that,} I can get proper guidance.
    \\ \textbf{Confirmation} 
       \begin{itemize}
         \item User have put their name, age, email id and type of emergency to request an appointment.
         \item User will be given a online meeting link if their request is accepted.
         \item User can share their medical history in message.
         \item User have to wait if all doctors are busy.
     \end{itemize}
    
     \item \textbf{As a} user \\ \textbf{I want to} get emergency services such as ambulance services or oxygen delivery at home
    \\\textbf{so that,} I can get immediate transportation service to hospital or get oxygen service in home.
    \\ \textbf{Confirmation} 
       \begin{itemize}
         \item User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number and house address to request an ambulance service or oxygen service.
         \item User have to select which service he/she needed (ambulance / oxygen).
         \item User will be able to see if ambulance or oxygen service is available or not.
         \item User can view ambulance or oxygen service details.
         \item User can call for reserve an ambulance service or oxygen service .
     \end{itemize}
     
    \item \textbf{As a} user \\ \textbf{I want to} search similar medicine
    \\\textbf{so that,} I can get alternative medicine if prescribed one is not found.
    \\ \textbf{Confirmation} 
       \begin{itemize}
       \item User have to put the medicine generic name to search for similar medicine brands.
       \item User can also search by medicine name.
       \item User can view the medicine indication.
       \item User can view the medicine price.
     \end{itemize}
     
    \item \textbf{As a} doctor \\ \textbf{I want to} consult with my patients and prescribe them medicine if needed
    \\\textbf{so that,} patients can get necessary treatments
    \\ \textbf{Confirmation} 
       \begin{itemize}
       \item Doctors can view request list with type of emergency to choose which patient to consult first.
       \item Doctors can confirm any request considering the type of emergency.
       \item Doctors can send prescription as message.
     \end{itemize}
     
    \item \textbf{As a} hospital stuff \\ \textbf{I want to} provide ICU, hospital bed, plasma
    \\\textbf{so that,} patients can get admit into hospital and also get plasma for treatment.
    \\ \textbf{Confirmation} 
       \begin{itemize}
       \item Hospital authority will update their available bed and ICU list. 
       \item Hospital authority will update their available plasma donor list.
     \end{itemize}
     
    \item \textbf{As a} emergency service provider\\ \textbf{I want to} provide ambulance and oxygen service to patients 
    \\\textbf{so that,} I can help people in need.
    \\ \textbf{Confirmation} 
       \begin{itemize}
       \item Service provider can view request list with client needs of ambulance or oxygen service.
       \item Service provider can accept their ambulance or oxygen service request.
       \item Service provider can contact with their client.
     \end{itemize}

\end{enumerate}
\section{Non Functional Requirements}


 \textbf {Performance Requirements:}
\begin{itemize}
    \item  The system must not accumulate high numbers of users without any fault.
    \item  Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.
    \end{itemize}
 \textbf {Security Requirements:}
\begin{itemize}
    \item 1. System will use secure database.
    \item 2. Normal users can just read or write information but they can not edit or modify existing information.
    \end{itemize}
 \textbf {Error Handling:}
\begin{itemize}
    \item 1. OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.
    \end{itemize}
 \textbf {Safety Requirements:}
\begin{itemize}
    \item 1. System use must not cause any harm to human users.
 \end{itemize}



\begin{appendices}
\chapter{Glossary}
\textbf{SRS:} A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

\textbf{ICU:} An intensive care unit (ICU), also known as an intensive therapy unit or intensive treatment unit (ITU) or critical care unit (CCU), is a special department of a hospital or health care facility that provides intensive treatment medicine.

\textbf{NID:} The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver's licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.


%\chapter{Analysis Models}
%\chapter{To Be Determined List}

\end{appendices}



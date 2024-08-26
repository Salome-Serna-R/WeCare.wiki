Deliverable 1
## **1.   Introduction**
**1.1.   Purpose**

The purpose of the We Care software is to provide a comprehensive mental health support platform that connects users with certified professionals, offering tools such as diagnostic questionnaires, personalized recommendations, and multimedia resources for emotional support. This project is developed in response to the growing need for fast and effective access to mental health services in a safe and easy-to-use environment, focusing on making the process more intuitive and accessible, with online doctors that simplify the appointment process and reduce the time needed to obtain care.

---

**1.2.   Scope**

Our project is called WeCare, this web application will provide an online chat where anyone who needs assistance can enter and speak with a doctor who is available at the time who can provide the patient with treatment based on the problem.
The main benefits will be that anyone can access a chat where they can view the psychologists who are online and be able to establish a conversation with them in search of professional help, also if they are looking for more personalized advice they can schedule an appointment with a personalized doctor, in this way it is easier for users to access mental health assistance and in this way, obtain the help that the patient needs in an appropriate time. Our main goal is to make mental health support as simple and intuitive as possible for anyone to access, which can reduce the number of people affected by this type of problems that have been increasing in society either due to lack of access to services or misinformation.

---

**1.3. Product Overview**

•	**1.3.1. Product perspective:** The system is not part of a larger one, basically, our product provides an easier way to access mental health care, unlike making an appointment, waiting for days, weeks or even months and finally meeting a doctor anywhere in your city, our software could simplify the wait to just a couple of minutes to be able to talk to a doctor in real time through an online chat.

•	**1.3.2. Product functions:** Even though the main function of our software is online chat, WeCare will also provide multimedia resources such as music or videos that will also help in the treatment process. The user will also be able to make an appointment, as already mentioned, with a specific doctor to start a personalized consultation. The doctor will be able to see the patient's history if he has treated the patient at any time.

•	**1.3.3. User characteristics:** The main users of our software will be any person that has any mental health disease or that wants assistance about his emotional intelligence, basically the profile of the main user of the web application will be the same as the profile of anyone who wants a psychologist, because our goal is that the web provides the same attention but more accessible.
The second type of users are going to be the doctors, wich will be the people that will keep the web running because they are the ones that provide the assistance. For a doctor to work with us, he will have to provide a degree certification where it shows that he is able to treat a patient. The doctors don’t need to have any kind of experience, so anyone with a degree can work with us.

•	**1.3.4. Limitations:**

**a) Regulatory Policies:** The application must comply with local and international regulations related to data privacy and security, such as GDPR, HIPAA, among others, since it handles sensitive mental health information.

**b) Hardware Limitations:** Although it is a web application, performance can be affected by the capacity of the server hardware, especially in high-concurrency situations. Scalability will depend on the infrastructure used to host the system.

**c) Interfaces with other applications:** Integration with external applications, such as calendars for appointment scheduling or payment services, is limited to the available APIs and restrictions imposed by these platforms.

**d) Parallel Operation:** The application must manage multiple users simultaneously, which can create challenges in terms of concurrency and performance. Django, being a WSGI framework, has limitations in handling large-scale asynchronous tasks.

**e) Audit Functions:** Audit functions need to be implemented to track changes in data and access to user information, especially in an environment where critical health information is handled.

**f) Control Functions:** Access controls must be rigorous, ensuring that only authorized users (psychologists and patients) can access specific information. Role and permission management is critical.

**g) Signal Handshake Protocols:** Since the primary communication in the application is through online chat, implementing efficient signaling protocols is critical to maintaining fluid, real-time communication.

**h) Quality Requirements (e.g., Reliability):** The application must be highly reliable, with minimal fault tolerance, as users rely on it for emotional support and medical consultations.

**i) Application Criticality:** As this is a mental health-oriented application, any service disruption could have serious consequences for users. This calls for a focus on redundancy and disaster recovery.

**j) Security and Safety Considerations:** Data security is paramount, requiring encryption both in transit and at rest. It is also essential to protect the application against common cyber attacks, such as SQL injections, Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF).

**k) Physical/Mental Considerations:** The interface must be accessible and easy to use, considering users with physical or mental disabilities, following the web accessibility guidelines (WCAG). 

---

**1.4. Definitions**

**•	API (Application Programming Interface):** A set of functions and procedures that allow the creation of applications that access the features or data of an operating system, application or other service.

**•	CRUD (Create, Read, Update, Delete):** Set of basic operations for manipulating data in databases.

**•	Django:** Web development framework in Python that allows the rapid creation of web applications with a robust and scalable structure.

**•	Frontend:** Part of a web application that interacts directly with the user, usually through a browser.

**•	HTTP (Hypertext Transfer Protocol):** Protocol used for data transfer on the web.

**•	JSON (JavaScript Object Notation):** Lightweight data exchange format, easy for humans to read and write, and easy for machines to parse and generate.
 
**•	MySQL:** Open source relational database management system.

**•	Python:** Interpreted and high-level programming language widely used for web application development, data analysis, automation, among others.

**•	SRS (Software Requirements Specification):** Document that completely describes the behavior of a system or software to be developed.

**•	UI/UX (User Interface/User Experience):** User interface (UI) and user experience (UX) refer to the design and interaction of users with software.

**•	We Care:** Name of the project in development that refers to a mental health support platform that connects users with mental health professionals.

 
## **2. References**

The We Care Software Requirements Specification (SRS) document includes the following supporting and reference information:


**a) Sample Input/Output Formats:**
```bash
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9893732/
```
This analysis compares the costs of traditional versus digital therapies, highlighting that digital interventions can greatly reduce costs, as well as improve accessibility and treatment adherence. 
```bash
https://bmcpublichealth.biomedcentral.com/articles/10.1186/s12889-022-13943-x
```
This study presents the results of a mental health questionnaire administered to university students, showing that 30% reported symptoms of depression, while 20% experienced severe anxiety. These results underscore the need for early and personalized interventions.


**b) Supporting or background information:**
**Increased demand for mental health services:** According to the World Health Organization (WHO), the COVID-19 pandemic is estimated to have resulted in a 25% increase in the prevalence of anxiety and depression worldwide in 2020 and 2021. This increase has overwhelmed traditional mental health services, creating an urgent need for alternative and accessible solutions.
```bash
https://www.who.int/news/item/02-03-2022-covid-19-pandemic-triggers-25-increase-in-prevalence-of-anxiety-and-depression-worldwide
```

**Inequality in access to care:** A study by the National Institute of Mental Health (NIMH) in 2022 revealed that in the United States, approximately 46% of adults with mental disorders did not receive treatment in the past year. This figure is even higher in rural regions and in countries with fewer resources, where access to mental health services is limited.
```bash
https://www.nimh.nih.gov/health/statistics/mental-illness
```

**Effectiveness of Telepsychology:** Several studies have shown that online therapy is as effective as in-person therapy for treating a wide range of mental disorders, including depression, anxiety, and post-traumatic stress disorder.


**c) Description of the Problems to be Solved:**
We Care is developed in response to current problems in access and provision of mental health services:
Limited access to professional therapy: With the increase in demand for mental health services, many people face long wait times to get an appointment with a professional, especially in rural or underserved areas.
Impact of social isolation: During and after the COVID-19 pandemic, a significant increase in anxiety, depression and other mental health problems has been observed due to social isolation and economic uncertainty. We Care aims to address these problems by providing quick access to emotional support resources and professional advice.
Lack of personalization in treatment: Traditional methods of mental health support often do not offer personalized solutions. We Care uses questionnaires and personalized recommendations based on data to provide more specific and relevant support for each user.

## **3. Specific requirements**

**3.1. External interfaces**

**User Login**

**Purpose Description:** Authenticate users through external authentication providers or internal authentication mechanisms. 

**Input Source:** User credentials. 

**Output Destination:** Authentication status. 

**Valid Range, Precision, and/or Tolerance:** Correct credentials. 

**Units of Measurement:** N/A. 

**Schedule:** Immediate. 

**Relations with Other Inputs/Outputs:** Interacts with user database and authentication services. 

**Screen Format/Organization:** Login form. 

**Window Format/Organization:** Dedicated login page. 

**Data Formats:** JSON, XML (for APIs). 

**Command Formats:** POST request. 

**Final Messages:** Success or error messages. 

---

**Registration Verification**

**Purpose Description:** Send verification emails through an external email service. 

**Input Source:** User email address. 

**Output Destination:** Email service. 

**Valid Range, Precision, and/or Tolerance:** Email delivery confirmation. 

**Units of Measurement:** N/A. 

**Schedule:** Immediate. 

**Relations with Other Inputs/Outputs:** Interacts with email services. 

**Screen Format/Organization:** Verification status. 

**Window Format/Organization:** Confirmation screen. 

**Data Formats:** JSON, HTML (email content). 

**Command Formats:** POST request. 

**Final Messages:** Verification email sent or error message. 

---

**Real-Time Assistance** 

**Purpose Description:** Provide real-time chat support using an external chat service. 

**Input Source:** User chat requests. 

**Output Destination:** Chat service. 

**Valid Range, Precision, and/or Tolerance:** Real-time communication. 

**Units of Measurement:** N/A. 

**Schedule:** 24/7 availability. 

**Relations with Other Inputs/Outputs:** Integrates with chat service API. 

**Screen Format/Organization:** Chat interface. 

**Window Format/Organization:** Chat window. 

**Data Formats:** JSON, WebSocket (for real-time data). 

**Command Formats:** WebSocket messages. 

**Final Messages:** Chat session initiation or error message. 

---

**Patient History Access** 

**Purpose Description:** Access patient history from an external database or cloud storage. 

**Input Source:** Psychologist's request. 

**Output Destination:** Patient history database. 

**Valid Range, Precision, and/or Tolerance:** Accurate and secure data. 

**Units of Measurement:** N/A. 

**Schedule:** Immediate access. 

**Relations with Other Inputs/Outputs:** Connects with patient database or cloud storage. 

**Screen Format/Organization:** Patient history view. 

**Window Format/Organization:** Secure access page. 

**Data Formats:** JSON, encrypted. 

**Command Formats:** GET/POST requests. 

**Final Messages:** Data retrieved or access error. 

---

**Emergency Assistance**

**Purpose Description:** Connect users with emergency services or support using external communication tools. 

**Input Source:** User request for emergency assistance. 

**Output Destination:** Emergency service contact. 

**Valid Range, Precision, and/or Tolerance:** Immediate connection. 

**Units of Measurement:** N/A. 

**Schedule:** 24/7 availability. 

**Relations with Other Inputs/Outputs:** Interfaces with emergency contact systems. 

**Screen Format/Organization:** Emergency contact interface. 

**Window Format/Organization:** Emergency assistance page. 

**Data Formats:** JSON, XML (for communication). 

**Command Formats:** API requests. 

**Final Messages:** Emergency contact made or error message. 

---


**3.2. Functions**


**FR01:** When a user needs immediate mental health assistancethe user support system must contact emergency support that must be available 24/7 incluiding phone calls. 

**FR02:** If a user logs in then the Mental Health Web Application shall display the user or psychologist page based on user type immediately the application must display the corresponding page immediately after the user logs in. 

**FR03:** If a user accesses the appointments section then the Appointment Scheduling System shall display the calendar with availability of appointments in real time and the user can achedule the appoinment easily. 

**FR04:** If a user needs real-time assistance then the communication module shall provide an online chat feature available 24/7 to connect users with available professionals the system shall provide an online chat functionality with instant response during the availability of professionals. 

**FR05:** When the date of a scheduled appointment is approaching the appointment scheduling system must send reminders that must have the date, time and user contact information and it be sent in advance, it should include email and SMS notifications. 

**FR06:** If a user wants to know their mental health status then the diagnostic tool shall provide mental health questionnaires with result analysis includes standard tests the system must provide mental health questionnaires with result analysis immediately. 

**FR07:** After a user completes a mental health questionnaire the recommendation engine should provide personalized recommendations  based on test results tailored to user needs the system must provide personalized recommendations based on test results immediately after the user completes the questionnaire. 

**FR08:** If a user wants to registrate then the Mental Health Web Application shall provide a registration functionality with email verification immediately the system must provide a registration functionality with email verification immediately. 

**FR09:** When a psychologist needs to access a patient's history the patinet management system must display patient data and consultation history that has to be accessible only by authorized psychologists, the patient's history should include notes and session records. 

**FR10:** If a user searches for specific mental health content then the content management system shall categorize content by mental health type based on user interests or needs resources are easily navigable by topic. 

**FR11:** After a session with a psychologist the feedback system must allow users to rate psychologists after appointments include star ratings and comments users can submit ratings and reviews. 

**FR12:** When a user needs reminders for daily activities the reminder system must allow users to set personalized reminders for daily activities that promote mental well-being, such as practicing mindfulness or taking breaks. The system must support setting different reminder frequencies and custom messages. 

**FR13:** If a user wants to maintain a personal journal the Mental Health Web Application should provide a journaling module where users can record their thoughts and emotions daily. The system must offer weekly summaries and analysis of the user’s emotional progress based on journal entries. 

**FR14:** When a user receives motivational quotes the Mental Health Web Application must send daily or weekly motivational quotes to users, designed to boost their motivation and well-being. The system must allow personalization of these quotes based on the user’s profile and preferences. 

---


**3.3. Usability requirements** 


**UR01: The interface must be easy to navigate for users of different skill levels.**

Efficacy: At least 95% of users, regardless of their technical skill level, should be able to complete a designated task (e.g., booking an appointment) without external help. 

Efficiency: Users with varying skill levels should be able to complete tasks within an average time of 2 minutes. 

Satisfaction: 90% of users should rate their experience navigating the interface as “satisfactory” or higher on post-use surveys. 



**UR02: The appointment system should allow scheduling in fewer than 3 clicks.**

Efficacy: 100% of users should be able to successfully schedule an appointment with no more than 3 clicks. 

Efficiency: The time taken to schedule an appointment should be under 30 seconds for all users. 

Satisfaction: 95% of users should express satisfaction with the simplicity and speed of the appointment scheduling process. 

 

**UR03: The selected colors and fonts must ensure good readability.**

Efficacy: The readability score of text content must meet at least a 90% pass rate in accessibility testing tools. 

Efficiency: Users should be able to read and comprehend key information on the screen within 5 seconds on average. 

Satisfaction: At least 95% of users should rate the readability of the interface as “easy to read” or higher in a post-use survey. 

 

**UR04: The system must provide immediate visual feedback when performing an action.** 

Efficacy: 100% of user actions should trigger immediate visual feedback within 0.1 seconds of the action being taken. 

Efficiency: Users should not experience delays in receiving visual feedback that exceed 0.5 seconds for any action. 

Satisfaction: 90% of users should report feeling confident that their actions were registered by the system, based on the provided feedback. 

 

**UR05: The mental health questionnaire must be accessible and understandable for all types of users.**

Efficacy: At least 95% of users from diverse backgrounds (including non-native speakers and those with disabilities) should be able to complete the questionnaire without assistance. 

Efficiency: The average time to complete the questionnaire should be less than 5 minutes for all user demographics. 

Satisfaction: At least 90% of users should find the questionnaire “clear and easy to understand” based on post-use feedback. 

---


**3.4. Performance requirements** 

**PR01:** The system must support up to 1,000 simultaneous users. 

**PR02:** Appointments must be confirmable in less than 2 seconds. 

**PR03:** The system must handle up to 1,000 appointment records monthly. 

**PR04:** Page load times must not exceed 3 seconds. 

**PR05: The database must process queries in less than 1 second.**
 
---


**3.5. Logic database requirements**

**LR01:** Store mental health questionnaire information securely and accessibly. 

**LR02:** Maintain a history of user appointments for a minimum period of 2 years.
 
**LR03:** Provide restricted access to patient records only to authorized psychologists.
 
**LR04:** Implement integrity constraints to prevent duplicate entries. 

**LR05:** Manage service subscriptions with the ability to update in real-time. 

---


**3.6. Design restrictions**

**DR01:** The system must comply with web accessibility standards (WCAG 2.1). 

**DR02:** Data must be stored on servers within the GDPR jurisdiction. 

**DR03:** The interface must be compatible with major browsers (Chrome, Firefox, Safari).
 
**DR04:** Critical services must be available at all times with a 99.9% SLA. 

**DR05:** The system must be designed to easily integrate new functionalities in the future.
 

 
## **4. Video**
```bash
https://youtu.be/2hAnuqBq5U4
```





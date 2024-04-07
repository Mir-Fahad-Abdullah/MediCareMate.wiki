[SRS-Software Requirement Specification for MediCareMate.pdf](https://github.com/Mir-Fahad-Abdullah/MediCareMate/files/14897881/SRS-Software.Requirement.Specification.for.MediCareMate.pdf)


# **Software Requirements Specification for MediCareMate**
Prepared by:

* Mir Fahad Abdullah - 2121572642
* Sairat Jamin Shefa - 2122172042
* Othi Sultana Neha - 2122083642
* Farjana Akter - 2031721642



North South University

Software Engineering (CSE - 327), 8 April 2024


# **Revision History**


| Revision | Date | Author(s) | Description |
| --- | --- | --- | --- |
| 1.0 | 07.04.2024 | Mir Fahad Abdullah | Chapter 1 - Introduction, Chapter 3 - Non Functional Requirement |
| 2.0 | 06.04.2024 | Sairat Jamin Shefa | Chapter 1 - Introduction|
| 3.0 | 07.04.2024 | Farjana Akter | Chapter 2 - Overall Description |
| 4.0 | 07.04.2024 | Othi Sultana Neha | Chapter 3 - Functional Requirements |



# Chapter 1

## Introduction

In an era where convenience is key and time is of the essence, accessing healthcare services efficiently remains a challenge for many. The traditional appointment scheduling processes, long waiting times and the complicated task of finding the right doctor frequently restrict patients access to timely medical care. In comparison to the current rapid advancements in mobile applications, the traditional appointment scheduling method is barely evolving. If a patient could find the right doctor and schedule an appointment using a user-friendly mobile application, that might eliminate the challenges of the traditional appointment scheduling processes.

### 1.1  Purpose

The major objective of this project is to reduce dependence on traditional appointment scheduling procedures by creating user-friendly **"MediCareMate"** mobile application that can be used to find specialized doctors, their specifications,  and their availability.  It can also be used for scheduling an appointment,  tracking of ongoing serial number, getting online medical health reports, make payments online, and obtain additional emergency medical services.  Doctors will be able view their daily schedules, and patients will identify the correct doctor and schedule an appointment with the help of this project.

### 1.2  Intended Audience
* Developers
* Project Managers
* Project Testers
* Quality Assurance Team
* Designers
* Stakeholders and Investors

### 1.3  Intended Use
* **Developers:**
The SRS outlines the responsibilities of software developers, designers, and testers  involved  in building the app. Developers can leverage this SRS to gain clarity on project objectives, prioritize areas of focus, identify potential enhancements, and assess opportunities for future upgrades or feature additions.

* **Project Managers:**
Individuals managing the development project ensure its alignment with business goals and track its progress. The SRS provides clarity on the project’s scope, objectives, and constraints, aiding project managers in making well-informed decisions.

* **Project Testers:**
This SRS can be used by testers to do software assessment in compliance with the specifications provided. This ensures a more organized testing process, as testers can readily understand where to focus their efforts and what types of errors or bugs to seek out based on the information provided in the SRS.

* **Quality Assurance Team:**
To grasp the intended behavior and features of the application, QA engineers who are responsible for confirming its functionality and quality rely on the SRS. This knowledge facilitates the development of exhaustive test cases to guarantee complete testing compliance.

* **Designers:**
The SRS provides valuable insights into user needs and activities for UI and UX designers, who are in charge of creating the app’s visual and interactive elements. This advice guides the design process, guaranteeing that the final interface meets user requirements and improves the user experience as a whole.

* **Stakeholders and Investors:**
Stakeholders can use the SRS to obtain a comprehensive understanding of the features, benefits, and purpose of the app. Stakeholders include individuals as well as organizations who have a stake in the app’s success.

### **1.4  Product Scope**

The Online Appointment System for visiting doctors strives to offer patients a convenient platform to schedule appointments with healthcare professionals. This system will streamline the process of booking appointments, reducing waiting times, and enhancing overall patient experience.

1. Log In: Users can securely log in to their accounts using the credentials they have registered.
2. Log out: Users have the option to log out of their accounts in order to safeguard their data.
3. Appointment: Users can schedule appointments with their preferred doctors.
4. Doctor Arrival and Departure time:  The system will record the arrival and departure times of doctors. Users will be notified at these times.
5. Ongoing Serial Numbers: Users will receive notifications regarding the current queue status and their estimated turn.
6. Review of Doctors: Users can submit reviews for doctors by leaving comments about their experiences.
7. Doctor and Patient Info: Information regarding doctors and patients will be securely stored for future reference.
8. Test List and Booking: Users will have access to a list of medical tests and can schedule appointments for these tests.
9. Payment: Users can securely make online payments for their appointments.


The objective of our web application is to:

1. Patients can easily schedule appointments with their preferred doctors from anywhere.
2. People can effortlessly find and schedule appointments saving time and avoiding hassle.

Goals:

1. Our aim is to ensure that everyone can secure appointments with the appropriate doctor.
2. Individuals can save time when scheduling doctor appointments.
3. Users have the option to receive health tips from online doctors, which can help them in emergency.

### **1.5  Risk Definition**

1. The threat of data breaches or privacy infringements can result in legal ramifications and a loss of trust.
2. In cases of unstable network connections, the conversation between the user and doctor may experience interruptions.
3. High concurrent user activity can lead to server congestion and increased traffic.
4. Technical malfunctions, payment failures, or disputes during online payment processing can lead to revenue loss and user dissatisfaction.


# Chapter 2
## Overall Description

**"MediCareMate"** is a user-friendly software designed that help people to book appointments with doctors easily.  It allows patients to create accounts and find the right doctor based on their specialty and location. Patients can then choose a convenient time for their appointment and schedule it with just a few clicks. The system sends reminders to patients so they don’t forget their appointments.  It also lets patients give feedback after their visit to help improve the service. Doctors can manage their schedules and profiles efficiently through the system. Our aims to make it hassle-free for both patients and doctors to schedule appointments and ensure everyone gets the care they need without any complications.

### 2.1  User Classes and Characteristics

This project can be designed to provide a comprehensive and user-friendly platform for scheduling appoint- ments, accessing medical services, and facilitating efficient communication between patients and doctors. Our project is user friendly and hassle-free so anyone can use this application for their emergency situation. Here are the users who can use the system.

* User can be a doctor
* User can be a patient
* User can be an admin
* User can be a guest

**Characteristics:**
Here are the characteristics of these user classes, that can be developed to serve everyone effectively.

**1.  Patients:**
* patients are seeking medical assistance for various health concerns or illnesses.
* Want to easily book appointments with doctors.
* Can see doctor’s professional profile.
* Require reminders for their appointments.
* Desire access to their medical history and test results.
* Appreciate options for providing feedback on their experience.


**2.  Doctors:**
* Doctors are offering healthcare services.
* Need tools to manage their schedules efficiently.
* Want secure access to patient records and medical histories.
* Seek ways to maintain professional profiles and credentials.

**3.  Admin:**
* Responsible for managing the operations of the healthcare facility.
* Require tools for appointment scheduling and calendar management and cancelation.
* Need access to patient records and administrative functions.
* Seek features for managing billing, insurance claims, and payments.
* Want reporting capabilities for analyzing appointment.

**4.  Guest:**
•	Can see doctor’s profile before deciding to schedule an appointment.
•	Require basic information about clinic services, locations, and contact details.
•	Can view the investigation list with pricing rates.





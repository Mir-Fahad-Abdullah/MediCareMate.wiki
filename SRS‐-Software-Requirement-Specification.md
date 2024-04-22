
[SRS-Software.Requirement.Specification.for.MediCareMate.pdf](https://github.com/Mir-Fahad-Abdullah/MediCareMate/files/15066977/SRS-Software.Requirement.Specification.for.MediCareMate.pdf)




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
* Can see doctor’s profile before deciding to schedule an appointment.
* Require basic information about clinic services, locations, and contact details.
* Can view the investigation list with pricing rates.

### 2.2  User Needs

In our **"MediCareMate”** project, users need a simple way to book appointments with doctors, receiving reminders to ensure they don’t miss them. They also require access to their medical records and test results for better understanding of their health. They can communication with doctors is essential for asking questions and sharing concerns. Users appreciate the chance to give feedback to improve the service. Ensuring the security of their personal information is crucial. They want convenient access to the appointment booking system, whether online or through an app. Users also seek information about doctors’ qualifications and specialties to make informed choices. Timely updates about appointments or any changes are important. Lastly, the flexibility to reschedule or cancel appointments easily is valued by users.

### 2.3  Operating Environment

Operating environment for the **"MediCareMate"** system is as listed below.

* Operating system: Any kind of OS which supports browsing.
* Database: MongoDB.
* Platform: HTML, CSS and Node.js.


### 2.4  Constraints

* We have to develop the application in Python language.
* The developed system must work in the client’s operating environment, which is Windows.
* There may be constraints on resources like appointment slots, medical staff, or clinic facilities.
* We have to finish the project within 2 months.

### 2.5  Assumptions

* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.


# Chapter 3
## Requirements

### 3.1  Functional Requirements

**User view:**

1. As a user, I want to see the doctor’s review and the doctor’s details so that I can get the best doctor according to patient demand.

**Confirmation:**

* Users have two options to share their experience and read others’ experience.
* Users can see the doctor’s details where the doctor got the MBBS degree, how many postgraduation degrees the doctor has, and what the doctor specializes in.
* Users see the star mark as a review of the doctor and the most popular doctor at the top of the screen of their search specialization.

2. As a user, I want to get an appointment with the doctors and get a serial for an investigation at the hospital so that i can save my time.

**Confirmation:**

* Users must send requests to get appointments with only one name for that doctor and get a serial number.
* Users can see the ongoing serial number and see the doctor’s arrival time and exit time.
* Users can see the investigation prices of hospitals and get an appointment for investigation.
* Users get their reports online by mail.
* Users can pay on online method.

3. As a user, I want to cancel my previous appointment if needed so that others can get that serial.

**confirmation:**

* Users also can apply for the next appointment at any time.
* The user can log out and clear his all history.

**Doctor’s view:**

As a doctor, I want to see the patient’s details and previous reports and comments on the patient so that I can give a better treatment to the patient.

**Confirmation:**

* The doctor has two options to share their patient review and read others’ reviews of the patients.
* A doctor can see the patient’s investigation report.
* The doctor set their profiles.

**Admin view:**

As an admin, I want add doctors list as well as hospital list and control the schedule so that everyone can use this easily.

**Confirmation:**

* Admin set the arrival and exit time of a doctor.
* Admin sends the reminder to the patient of their appointments.
* Admin gives the investigation report to the patient.
* Admin can view the doctor and patient profiles.

**Guest User View:**

As a guest, I just want to see the doctor’s profiles and investigation list with price rates so that i can know about the site.

### 3.2	Non Functional Requirements

**Performance Requirements:**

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

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**MediCareMate:** The platform developed in this project, is designed to facilitate doctor appointments, booking medical tests, online payment, and many more.

**Doctor Appointment:** A doctor appointment system facilitates the scheduling of appointments between patients and healthcare providers. It typically includes features such as appointment booking, availability management, patient registration, and notifications. The system aims to streamline the process of booking appointments, ensuring efficient use of both patients' and doctors' time while enhancing the overall patient experience.

**Medical Tests:** Medical tests refer to diagnostic procedures conducted by healthcare professionals to assess a patient's health status, detect diseases, monitor treatment effectiveness, or screen for potential health issues. These tests can include various methods such as blood tests, imaging studies (like X-rays, MRIs, or CT scans), biopsies, urine tests, genetic tests, and other specialized examinations.

**User Reviews:** User-generated feedback and assessments available on the platform, assisting other users in making informed decisions.

**Payment Processing:** The system used by the hospital/clinic/chamber to receive payments securely from patients through this platform.






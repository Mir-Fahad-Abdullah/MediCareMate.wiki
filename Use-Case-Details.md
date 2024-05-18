# Use Case Details
### Title: Create Account

**Actors:**

1. Patient
2. Doctor
3. Administrator (Admin)

**Scenario:**

1. The user enters their details such as name, email address, contact number, password, confirm password and selects their role (Patient, Doctor).
2. The system validates the entered information for completeness and correctness.
3. If the information is valid, the system proceeds to create the account and assigns the information of new user into the database based on the selected role.

**Precondition:**

1. URL of “Create Account” hyperlink page.
2. Password must be unique.
3. User’s information must be valid in order to create an account.

**Post-condition:**
1. Successful: Account created successfully.
2. Unsuccessful: Continue on the current page; no new users can be created. Therefore, show error message indicating the reason for failure (e.g., invalid email format, incomplete information).

**Exception:** Stay in the same page if possible.

### Title: Login

**Actors:**

1. Patient
2. Doctor
3. Administrator (Admin)

**Scenario:**

1. The user enters their registered email address and password.
2. The entered password is checked against the stored data by the system.
3. If the given email and password is valid and match an existing account the user would be able to log into the system.
4. After logging in, the user is directed to their designated dashboard, which is determined by their role (Admin, Patient, or Doctor).

**Precondition:**

1. URL of “login” page from web browser.
2. Email and password must be valid in order to log into the system.

**Post-condition:**

1. If successful: The user is logged into the system and directed to their respective dashboard.
2. If unsuccessful: The user might have entered wrong or invalid email and password. Therefor user won’t be allowed to log into the system. The system displays an error message indicating the reason for login failure (e.g., incorrect email or password).

**Exception:** Remain on the same page, allowing the user to try again.

### Title: View Patient’s Profile

**Actors:**

1. Patient
2. Doctor

**Scenario:**

1. A patient logs into the system and finds his previous checkup records in patient’s profile.
2. For doctor, after login to the system he can visualize the previous checkup records of a specific patient from that patient’s profile.
3. Doctor can search a patient’s profile simply by patient ID.

**Precondition:**

1. URL of “View Patient’s Profile” page from web browser.
2. patient ID must be valid.
3. For access to a Patient's Profile, the patient needs to have previous checkup records. A newly created patient account cannot have Patient’s Profile

**Post-condition:**

1. If successful: The user can view the patient's profile and check-up records.
2. If unsuccessful:
• The patient might be a new user.
• Doctor might have entered wrong patient ID.
• The system displays an error message indicating the reason for the failure (e.g., incorrect Patient ID).

**Exception:** Stay in the same page if possible.


### Title: View Doctors List

**Actors:** Patient

**Scenario:**

1. User can visualize list of specialist doctors from different hospitals along with their ratings and reviews. 
2. User can visit to the doctor’s profile to see doctor’s specialization, doctor’s availability and timing, doctor’s chamber location, visiting charge.

**Precondition:**

1. URL of “View Doctors List” page from web browser.
2. The user must be logged into the system.
3. The user must select the option to view the doctor’s profile.

**Post-condition:**

1. If successful: The user can see the list of doctors and their specifications.
2. If unsuccessful: If the system encounters an error while retrieving the list of doctors from the database, it displays an error message to the user, informing them about the issue and suggesting they try again later.

**Exception:** Stay in the same page if possible.

### Title: Booking Appointment

**Actor:** Patient

**Scenario:**

1. Patient logs into the system.
2. Select Doctor
3. Choose date and time slot
4. Confirm Booking
5. Sent confirmation notification

**Exception:**

1. Required page not found
2. No Database Connection.
3. prompt to login again.  

**Precondition:**

1. Patient must be registered and have an account in the system.
2. Patient must be logged in to access the appointment booking feature.
3. The selected doctor must be available for appointments during the requested time slot.
4. Patient must provide necessary personal and medical information for appointment booking.

**Post condition:**

Successful: Patient successfully Booking appointment to the system.

Unsuccessful: 

1. If selected doctor becomes unavailable, offer alternative doctor options.
2. If technical issue then showing ‘Stay in same page’.
3. If patient's session expires during submission, ‘Prompt to login again’. 

Exception: Stay in same page if possible


### Title: Online Report 

**Actor:** Patient, Doctor & Admin

**Scenario:**

1. Doctor selects the specific report or test results to view. 
2. Patients can see report or test.
3. Admin confirms successful submission.   
4. Admin retrieves and displays the requested report or test results.

**Exception:**

1. Required page not found
2. No Database Connection.
3. prompt to login again.  

**Precondition:**

1. Patient and doctor must be registered and have an account in the system.
2. Patient must have medical condition.

**Post-condition:**

Successful: Doctor successfully submission report or test to the patient.
Unsuccessful: 
1. If selected doctor becomes unavailable, offer alternative doctor options.
2. If technical issue then showing ‘Stay in same page’.
3. If patient's session expires during submission, ‘Prompt to login again’.

Exception: Stay in same page if possible.

### Title:  Investigation List and Booking

**Actor:** Patient, Admin

**Scenario:**

1. Patient logs into the system.
2. Choose Hospital
3. Patient can see the price list of various hospital
4. Choose date and time 
5. Confirm Booking
6. Get Serial
7. Sent confirmation notification


**Exception:**

1. Required page not found
2. Price list does not show
3. No Database found.
4. prompt to login again. 

**Precondition:**

1. Patients must be registered and have an account in the 
system.
2. Patients must be logged in to access the booking feature.
3. The hospital must have all the investigations/tests
available.
4. Admin must show the price rate of all the 
investigation/test.

**Post-condition:**

Successful: Patient successfully see and book for desire tests to the system.

Unsuccessful: 
1. If there is a technical issue, then show ‘Stay on the same page’.
2. If patient's session expires during submission, ‘Prompt to login again’. 

**Exception:** Stay on the same page if possible.


### Title:  Ongoing Serial

**Actor:** Patient & Doctor

**Scenario:**

1. Patients can see the current serial number.
2. Patients can see how many serials are left.
3. Doctors can have a next serial by pressing next.

**Exception:**

1. Required page not found
2. Serial not updated.
3. Cannot have next serial.

**Precondition:**

1. Patients and doctors must be registered and have an 
account in the system.
2. Patients must have a serial number.

**Post-condition:**
Successful: Doctor successfully get the next patient

Unsuccessful: 

1. If patients are not available, then the next serial will get the position.
2. If there is a technical issue, then show ‘Stay in the same page’.
3. If patient's session expires during submission, ‘Prompt to login again’. 

**Exception:** Stay on the same page if possible


### Title: Online Payment

**Actors:** 

1. Patient
2. Admin

**Scenario:** 

1. A patient can make online payment to book appointment and medical tests by using bKash or credit card.
2. The system securely processes the payment using integrated payment gateways or third party payment processors.
3. Upon successful payment processing, the system confirms the transaction and provides a payment receipt to the patient.
4. The admin receives the notification of successful payment.

**Precondition:**

1. The patient must be registered and logged into the “MediCareMate” Website.
2. The patient using phone number or credit card number must be valid to make payment.
3. The patient must put valid amount to make payment.
4. The admin must have access to the system administration panel.

 
**Post-condition:**

1. Successful: The patient receives confirmation of the successful payment along with a payment receipt.
2. Unsuccessful: The user might have entered wrong or invalid phone number or credit number. The system displays an error message indicating the reason for payment failure.

**Exception:** Remain on the same page, allowing the user to try again.

### Title: Review

**Actors:**

1. Patient
2. Administrator(admin)

**Scenario:**

1. The user select the option to submit a review and provide their feedback which may include ratings and comment.
2. The Admin accesses the review management dashboard to review the submitted feedback.
3. The admin evaluates the content of the review for relevance, appropriateness and compliance with guidelines.

**Precondition:**

1. The patient must be registered and logged into the “MediCareMate” Website.
2. The patient must be received services from “MediCareMate” website.
3. The admin must have access to the system administration panel.

**Post-condition:**

1. If successful: The approved reviews are visible to other users, providing insights into the quality of the services. 
2. If unsuccessful: The user id must be invalid or database server error. The system displays an error message indicating the reason for the failure.

**Exception:** Remain on the same page, allowing the user to try again.






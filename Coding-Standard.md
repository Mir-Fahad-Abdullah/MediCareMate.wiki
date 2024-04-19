# Coding Standards: (JavaScript)

## Variable Name:
* Should use descriptive and meaningful names for variables. 

* For variable names should use the Camel Casing convention. 

**Example:**

patientName 

appointmentDate

For Boolean type variables, start with "is/has/have". (if it’s not necessary then you can use Camel naming convention. 

**Examples:**

doctorAvailable = True

## Constants Name:
Constants should be all upper case, with underscores separating words.

**Example:**

MAX_APPOINTMENTS_PER_DAY 

VISITING_CHARGES

## Method Name:
Method name should use lower Camel Case.

**Example:**

function scheduleAppointment() 

function isAppointmentAvailable() 

## Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**.

## Class Name:
Class names should normally use the Pascal Casing convention.

**Example:**

class AppointmentBooking:

.........

## Exception Names:
Because exceptions should be classes, the class naming convention applies here.

However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

## Indentation: 
Use 4 spaces per indentation level, saving horizontal space is not always a priority.

**Example:**

if (patientNumber == null):

    return doctorNotAvailable()
    






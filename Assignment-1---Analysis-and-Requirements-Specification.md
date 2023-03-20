# 1. Introduction
## 1.1 Purpose
The SRS (Software Requirements Specification) document is intended for the Software architect, the programmer and the tester. It is used to record, implement and test the solution for each problem. The document is made by the user requirement.

## 1.2 Extent
The solution addresses is to make the inscription in erasmus more easy. So, the software will have all the information of the candidates and can make all the paper by itself. The name of the software will be Mobility-Online, version: 1.0.
The software will be a new solution, it will make all the paper by itself, and we will have all the data of the student on the site. To make it simple, the software will save a lot of time and headache by being dematerialized.
## 1.3 Definitions, acronyms and abbreviations

 - EOSM: European Office of Student Mobility
 - Form FADF-0: Faculty Affiliation and Designation Form
 - Form MLSM-1: Motivation Letter for Student Mobility
 - Form UVEPAR-2: University Verification of ECTS Points and Academic Records
 - Form CPUF-3: Catalogue of Partner Universities and Faculties
 - Form PLPUF-4: Preference List of Partner Universities and Faculties
 - Document MPAD-5: Mobility Program Acceptance Document
 - FPA: Faculty Programme Administrators 
## 1.4 References

## 1.5 Document structure
Summary:

 2. General description
 3. Functional requirements
 4. Non-functional requirements
 5. Screenshots

# 2. General description
## 2.1 Product perspective
The software will be entirely new and it will independant. The result sould look like a website.
## 2.2  Product Features
Student or admin and FPA Register
Login
Apply 
Space with all the document
The the advencment 
Admin part
Look for student, and can change things
## 2.3 User characteristics
Student
Admin
FPA
## 2.4 Limitations
As the software is a website, it need to be accessible and to be host. But the objective of the website is to sent student in Erasmus, so it needs to be accessible worldwide. In the site, the student will put some personal information. So we need to be sure it is protected.
## 2.5 Assumptions and dependency
The software is a website, so it can be impacted by some API.
## 2.6 The rest
# 3. Functional requirements
**Identifier**| FR-01
-|-
**Claim** |The system will have a log in and register
**Explanation** |If a student want to join the process to go in erasmus, he need to have an account
**Verification method** |He need to have a email and a password
**Priority [1-5]** |1
**Source/Origin** |Student

**Identifier**| FR-02
-|-
**Claim** |The system will give information on the student to the admin
**Explanation** |The administrator need to have access to everything. And see where the student are in the process
**Verification method** |A search bar, where the admin can put the name of the student
**Priority [1-5]** |1
**Source/Origin** |Admin

**Identifier**| FR-03
-|-
**Claim** |The system will put the information of the student on the form needed.
**Explanation** |The point of the site is to not be bother with paper. So the site need to put the information he have directly on the form.
**Verification method** |If all the information are here he put it in the form.
**Priority [1-5]** |2
**Source/Origin** |Student

**Identifier**| FR-04
-|-
**Claim** |The system will put the information of the student on the form needed.
**Explanation** |The point of the site is to not be bother with paper. So the site need to put the information he have directly on the form.
**Verification method** |If all the information are here he put it in the form.
**Priority [1-5]** |2
**Source/Origin** |Student
## 3.1 Dynamics of request realization
The priority 1 is the most important one. Without it, the site won’t do anything. There would be some possible implementation in the future, if the form change and need other information.
# 4. Non-functional requirements
## 4.1 Software layout
The software is a website, so it needs to have the minimum of a graphical interface. But as it is for register to Erasmus, it's not necessary to be beautiful.
## 4.2 Usability of software
The software is meant to be used all around the world. It needs to be translated as much as possible.
## 4.3 Software performance
The software does not need a lot of performance, it is used to stock some data, but not that much. After, the result need to be precise, and the site it needs to be accessible all time.
## 4.4 Software execution and environment
The software does need require anything to the user, only access to internet and a computer or phone. But we need to stock the data and letting it accessible. So we need a server for the enterprise part.
## 4.5 Security and privacy
The software is in need of security. When the student register, he put a password so no one can access his account. And the student put his personal information, that is sensitive information to be protected. So there is to thing to protect, the account of the user and the data.
## 4.6 The rest

# 5. Screenshots
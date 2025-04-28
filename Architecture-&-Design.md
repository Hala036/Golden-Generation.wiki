# **Architecture**
## **1. System Overview**
The "Golden Generation" platform aims to connect retirees with various services, events, and volunteer opportunities. It enables retirees to register, log in, request services, apply to volunteer, send messages, participate in events, and receive notifications. The system also provides administrative functionalities for managing retirees, events, services, and analyze system data.  
## **2. System Components**
### • Presentation Layer
**Description:** This layer is responsible for the user interface and user interaction. It presents information to the user and captures user input.

**Tools:**

* React: For building interactive user interfaces.
* HTML/CSS: For structuring and styling the web pages.
* JavaScript: For handling user interactions and dynamic content.

**Responsibilities:**
* Displaying data to users (e.g., event lists, user profiles).   
* Collecting user input (e.g., registration forms, service requests).   
* Validating user input (basic client-side validation).   
* Communicating with the backend layer (API calls).

**Examples:** login page, signup page, user/admin profile.

<img width="550" alt="Screenshot 2025-04-27 at 1 31 58" src="https://github.com/user-attachments/assets/34d26a85-4972-4144-b6d4-18d1783b0b90" />
<img width="550" alt="Screenshot 2025-04-27 at 1 35 06" src="https://github.com/user-attachments/assets/60eb6848-e3a3-483a-b9c2-07f81d4a63f4" />
<img width="550" alt="Screenshot 2025-04-27 at 1 28 15" src="https://github.com/user-attachments/assets/b976cc34-3729-4468-b044-993b50fa1c62" />


### • Business Logic Layer
**Description:** This layer handles the application's core logic, data processing, and business rules.

**Tools:**

* Node.js : A JavaScript runtime and framework for building server-side applications.

**Responsibilities:**
* User authentication and authorization.   
* Data validation and processing.   
* Implementing use case logic (e.g., registering users, matching services, managing events).   
* Database interaction.
* API endpoint management.

### • Data Layer
**Description:** This layer is responsible for data storage and retrieval.
**Tools:**
* Firebase Cloud Firestore: A scalable NoSQL cloud database provided by Firebase, used to store and sync data in real time across clients. It supports structured collections and documents, and integrates seamlessly with Firebase Authentication and Cloud Functions.
* Firebase Storage: Used for storing user-generated content like profile pictures and documents, with secure upload/download capabilities.

**Responsibilities:**
* Storing user data, event details, service information, etc.   
* Data retrieval for the backend layer.   
* Ensuring data integrity and consistency.

![image](https://github.com/user-attachments/assets/fabf81cf-cd91-4a1e-88a0-53df867bfc33)




# **design**
![NoSQL database design](https://github.com/user-attachments/assets/ecaed8a0-b2a3-40e4-b9bd-0f3f13dfffa8)

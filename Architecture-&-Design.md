# **Architecture**
## **1. System Overview**
The "Golden Generation" platform aims to connect retirees with various services, events, and volunteer opportunities. It enables retirees to register, log in, request services, apply to volunteer, send messages, participate in events, and receive notifications. The system also provides administrative functionalities for managing retirees, events, services, and analyze system data.  
## **2. System Components**
### Presentation Layer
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

![image](https://github.com/user-attachments/assets/7818e4d1-06f9-4bf0-affa-500b2a1ef05a)![image](https://github.com/user-attachments/assets/90eafb36-d4c9-4838-a36b-ad5d4a7ae9cd)
![image](https://github.com/user-attachments/assets/6c95cc82-6516-4d55-bcfc-25160755622a)
<img width="294" alt="image" src="https://github.com/user-attachments/assets/4c27f0ca-9012-4d4c-abe7-f478ecc60399" />


### Business Logic Layer
**Description:** This layer handles the application's core logic, data processing, and business rules.

**Tools:**

* Node.js : A JavaScript runtime and framework for building server-side applications.

**Responsibilities:**
* User authentication and authorization.   
* Data validation and processing.   
* Implementing use case logic (e.g., registering users, matching services, managing events).   
* Database interaction.
* API endpoint management.

### Data Layer
**Description:** This layer is responsible for data storage and retrieval.
**Tools:**
* Firebase Cloud Firestore: A scalable NoSQL cloud database provided by Firebase, used to store and sync data in real time across clients. It supports structured collections and documents, and integrates seamlessly with Firebase Authentication and Cloud Functions.
* Firebase Storage: Used for storing user-generated content like profile pictures and documents, with secure upload/download capabilities.

**Responsibilities:**
* Storing user data, event details, service information, etc.   
* Data retrieval for the backend layer.   
* Ensuring data integrity and consistency.

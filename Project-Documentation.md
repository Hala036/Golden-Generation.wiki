# Golden Generation - User Manual

## Time Banking Platform for Community Engagement

## Table of Contents

1. [Introduction](#introduction)
2. [System Requirements](#getting-started)
3. [Installation Instructions](#getting-started)
4. [User Roles & Permissions](#user-roles--permissions)
5. [Getting Started](#getting-started)
6. [Retiree Guide](#retiree-guide)
7. [Admin Guide](#admin-guide)
8. [Super Admin Guide](#super-admin-guide)
9. [Accessibility Features](#accessibility-featuresP)
10. [Glossary](#glossary)

## Introduction

### What is Golden Generation ?

Golden Generation is a web-based time banking platform designed to strengthen community bonds and support retirees through mutual assistance and social engagement. The platform enables community members to exchange services, participate in events, and build meaningful connections.

### The Problem We Solve

Many retirees face challenges with:

\- **Social Isolation**: Limited opportunities to connect with others

\- **Service Access**: Difficulty finding help for daily tasks

\- **Community Engagement**: Lack of structured activities and events

\- **Skill Sharing**: No platform to share valuable life experiences

### The Target Audience

**Retirees aged 50 and above** who are looking to stay active, socially engaged, and contribute to their communities through volunteering, events, and shared interests.

Additionally, the platform is also designed for **community administrators and organization staff** who manage retirees, coordinate activities, and oversee settlement-based operations.

## System Requirements

**Software Requirements:**

- - **Supported Languages:** Hebrew, English
    - **Technologies:**
      - React (Frontend)
      - Node.js (Backend)
      - Firebase (Authentication, Database, Storage)
      - Vite (Development and Build Tool)
      - JavaScript, TypeScript
      - HTML, CSS

## Installation Instructions  

Link to the webapp: <https://golden-generation.vercel.app/login>

## User Roles & Permissions

| Feature | Retiree | Admin | Super Admin |
| --- | --- | --- | --- |
| **Profile Management** | ✅ View & Edit Own | ✅ View All in Settlement | ✅ View All System-wide |
| **Event Participation** | ✅ Join Events | ✅ Create/Edit Events | ✅ Create/Edit All Events |
| **Event Creation** | ❌   | ✅ Settlement Events | ✅ All Events |
| **Volunteer Registration** | ✅ Register as Volunteer | ✅ Assign Volunteers | ✅ Assign All Volunteers |
| **Service Requests** | ✅ Submit Requests | ✅ Manage Settlement Requests | ✅ Manage All Requests |
| **User Management** | ❌   | ✅ View Settlement Users | ✅ Manage All Users |
| **Settlement Management** | ❌   | ❌   | ✅ Add/Remove Settlements |
| **Analytics** | ❌   | ✅ Settlement Analytics | ✅ System-wide Analytics |
| **System Settings** | ❌   | ❌   | ✅ Configure Platform |

## Getting Started

### Installing Golden Generation to Your Phone (PWA)

Golden Generation is a Progressive Web App (PWA), which means you can install it to your home screen and use it like a native app — without needing to visit the browser every time.

#### 📱 iOS (iPhone & iPad)

1. Open **golden-generation.vercel.app** in **Safari**.
2. Tap the **Share** icon at the bottom of the screen.
3. Scroll down and tap **“Add to Home Screen.”**
4. Tap **Add** in the top-right corner.  
    The app will now appear on your home screen like any other app.
<img width="132" height="287" alt="image" src="https://github.com/user-attachments/assets/50937454-4642-4577-8625-047b3ea248a6" />
<img width="131" height="285" alt="image" src="https://github.com/user-attachments/assets/2a93e43e-f5e9-4630-b282-05919fac16b3" />
<img width="131" height="285" alt="image" src="https://github.com/user-attachments/assets/9cf7eff3-67d6-4f5f-98b6-f71bc6499acd" />
<img width="106" height="115" alt="image" src="https://github.com/user-attachments/assets/f2d931e1-8fbf-4934-aebe-01fb38b8425e" />


#### 🤖 Android

1. Open **golden-generation.vercel.app** in **Chrome**.
2. You should see a pop-up at the bottom saying **“Add Golden Generation to Home Screen.”**
    - If not, tap the **three-dot menu** (⋮) in the top right corner.
3. Select **“Install App”** or **“Add to Home Screen.”**
4. Confirm when prompted.  
    The app will now be available from your home screen.

💡 Tip: Make sure your internet connection is active when installing the app for the first time.

### Creating Your Account

#### Step 1: Access the Platform

1. Open your web browser (Chrome, Firefox, Safari, or Edge)
2. Navigate to the Golden Generation website
3. Click the **“Sign Up”** button

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/c23a3311-89df-40bb-999f-635e9fcc3e08" />

#### 🔶 **Important:** Registration is open to users aged **50 and above** only

#### Step 2: Choose Your Settlement

1. Select your settlement from the dropdown menu
2. If your settlement is not listed, contact your community administrator
3. Click **“Continue”**

<img width="336" height="360" alt="image" src="https://github.com/user-attachments/assets/74c25e1f-85de-4772-aace-e4836b805d97" />

#### Step 3: Create Your Credentials

1. Enter your email address
2. Choose a username (this will be visible to other community members)
3. Create a strong password (minimum 8 characters with uppercase, lowercase, and number)
4. Click **“Continue”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/7f11ccca-9c79-4495-923c-deb77b22f837" />



#### Step 4: Personal Information

1. Fill in your contact information (phone number, address)
2. Select your marital status
3. Choose your native language and Hebrew proficiency level
4. Indicate if you’re a new immigrant and provide arrival details
5. Click **“Continue”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/3667f21e-fef0-40e2-9425-120e3af9d924" />
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/6e0ff681-7194-40d0-93fb-388393a8ea67" />

#### Step 5: Work Background

1. Select your professional background from the categories
2. Choose your retirement status
3. Add any academic degrees or certifications
4. Click **“Continue”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/a5d50198-03ae-41bd-99b3-13888ec14107" />
<img width="468" height="270" alt="image" alt="image" src="https://github.com/user-attachments/assets/25ebc6e3-4f42-4d8e-aadb-36385fd1c893" />

#### Step 6: Lifestyle & Interests

1. Select your hobbies and interests
2. Indicate if you have a car or carry a weapon
3. Add any health conditions (optional)
4. Click **“Continue”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/487804fb-0e37-44cc-b6ff-57143191d7d3" />
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/e5ebc6e7-fc11-4a0f-ba10-177e0b115176" />

#### Step 7: Veterans Community

1. Indicate your military service history
2. Add any relevant community service experience
3. Click **“Complete Registration”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/483c3c7d-7180-4ef1-8888-ca88ca8fb7df" />
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/59a4d710-6a81-4511-81a1-f5b8ddb1da14" />

### Logging In

1. Go to the Golden Generation 2 website
2. Enter your email address and password
3. Click **“Sign In”**
4. You’ll be redirected to your personalized dashboard

## Retiree Guide

### Dashboard Overview

Your dashboard is your central hub for all community activities. It includes:

\- **Upcoming Events**: Events you can join

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/aceb14ff-540c-444f-bcab-5d2267030851" />

\- **Retiree Search & Filter**: Search for another retiree in your settlement by interests and jobs.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/32397bcb-7201-4cdb-86cb-5a041a0391e6" />

\- **Service Requests**: Help you need or can provide

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/2c6d8eb1-3c67-4345-8400-c3af3777730a" />

\- **Volunteers**: Opportunities to help others

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/8b623854-cfd5-4320-9e6b-6a9028c18d92" />

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/790b096a-f0cc-4118-9792-a787771ce92d" />

\- **Calendar**: View all your joined/created events

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/88ed27fb-7a4d-4118-be95-f819382975fe" />

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/a8919894-26fb-497b-be23-0272429e0094" />

\- **Messages**: Community communications and private messages

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/9f9d88b8-5b40-4a4c-b851-a2bd6b1a34e9" />

\- **Settings**: Manage your account

<img width="456" height="175" alt="image" src="https://github.com/user-attachments/assets/bc273c64-204a-4b92-847f-3eb437a569bf" />

\- **Support** : Asking for help from your admin

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/d56d1636-6fda-4c52-a9bd-94342f96f56f" />

### Managing Your Profile

#### Editing Your Profile

1. Click on the **“Settings”** icon (usually a gear symbol).
2. Select **“Edit Profile”** from the menu.
3. Update any information you’d like to change, such as your name, contact details, or interests.
4. Click **“Save Changes”** to update your profile.

#### Adding or Changing Your Profile Picture

1. In your profile settings, click **“Change Photo”**.
2. Select an image from your device (JPG, PNG, GIF, or WebP format, up to 5MB).
3. Crop the image if needed.
4. Click **“Save”**.

## Event Management and Calendar (for Retirees)

The Event Management and Calendar module lets you:

\- View upcoming events in your community

\- Create new events (with manager approval)

\- Join or leave events

\- See your personal schedule in a color-coded calendar

### 1\. Viewing Events

- Go to **“Upcoming Events”** or open your **Calendar** from the icon.
- Events are color-coded by category (e.g., Sports, Health, Education).
- Use filters to find events by category, date, or location.
- Click on any event to see full details: title, image, description, location, date, time, and participant list (if you are the creator).

### 2\. Creating a New Event

As a retiree, you can suggest new events for your community. These will be reviewed by a manager before being published.

#### Step-by-Step: Creating an Event

1. Click **“Create Event”** in your dashboard or click a date in the calendar and select “Create Event.”
2. Fill in the event details:
    - **Title**: Enter a clear event name (3–100 characters).
    - **Category**: Choose from the list (e.g., Sports, Health, Education). If you don’t see a suitable category, ask your manager to add one.
    - **Start and End Date**: Select the event date(s). You can create single-day or multi-day events.
    - **Start and End Time**: Set the times (must be at least 30 minutes apart, and not in the past).
    - **Location**: Enter where the event will take place (physical address or online link).
    - **Description**: Add details about the event (up to 1000 characters).
    - **Participant Limit**: Set the maximum number of participants (1–1000).
    - **Image**: (Optional) Upload a photo (JPG/PNG/GIF/WebP, up to 5MB).
3. Review your information. The system will check that:
    - The event is not in the past.
    - The end time is after the start time.
    - The duration is at least 30 minutes.
4. Click **“Create Event”**.

**Note:** Events you create will be set to **Pending Approval**. A manager will review and approve or reject your event. You’ll receive a notification when a decision is made.

### 3\. Managing Your Events

- **Edit or Delete**: You can edit or delete only the events you created, as long as they are not yet approved or have not started.
- **View Participants**: If you created the event, you can see who has joined.
- **Join/Leave**: For any event, you can click **“Join”** to participate or **“Leave”** to cancel your registration (You will see a “**joined**” badge on the event card that you have joined).

### 4\. Calendar Features

- **Views**: Switch between Month, Week, or Day views.
- **Navigation**: Use arrows or the date picker to move between dates.
- **Color Coding**: Each event category has its own color for easy identification.
- **Quick Create**: Click any date in the calendar to open the event creation form.

### 5\. Event Approval System

- Events created by retirees are **pending** until approved by a manager.
- Managers see a list of pending events and can approve or reject them.
- You will be notified automatically when your event is approved or rejected.

### 6\. Permissions and Roles

| User Role | What You Can Do |
| --- | --- |
| **Retiree (You)** | Create events (pending approval), edit/delete your own events, join/leave events |
| **Manager/Admin** | Approve/reject events, edit/delete any event, view all participants, manage categories |
| **System Admin** | All manager permissions, plus manage associations and advanced settings |

- **Editing/Deleting**: You can only edit or delete events you created.
- **Joining/Leaving**: You can join or leave any event that is open for registration (You will see a “**joined**” badge on the event card that you have joined).
- **Category Management**: Only managers can create new categories or assign custom colors.

### 7\. Example Event Categories

- **House party**
- **Lecture**
- **Social event**
- **Trip**
- **Vacation**
- **workshop**

All categories are available in Hebrew and English .

### 8\. Tips

- **Check your calendar regularly** for new events and updates.
- **Join early**: Some events have limited spots.
- **Contact your manager** if you want a new event category or have questions about event approval.

### Retiree Search & Filter

**Viewing Retiree Profiles**

1. Go to **“Retiree Search”** from the main menu.
2. Browse the list of all retirees from your **settlement** (excluding yourself).
3. Click on a retiree to view their **full profile**.
4. The profile includes name, age, gender, previous job title, interests, and hobbies.
5. Click **“Send Message”** to contact the retiree directly.

**Filtering Retirees**

1. Use the **filter options** at the top of the screen:
    - **Interests** (multi-select)
    - **Job Titles** (multi-select)
2. You can filter by one or more fields.
3. The list updates **automatically in real-time** based on your selections.

**Filtering Logic**


- If you select **interests or job titles** as well, only retirees who match **all selected filters** will be shown.

**Example**

If you choose:

- Interests: “Gardening”, “Reading”
- Hobbies: “Chess”
- Job Title: “Teacher”

Only retirees from your settlement who have at least one of the selected **interests**, **and** the job title “Teacher” will appear.

### Support

### \- If you need assistance, click on “Support” in the sidebar to contact your community administrator

### Requesting Help

#### Submitting a Service Request

1. Click **“Request Help”** in your dashboard.
2. Select the type of service you need:
    - **Home Maintenance**: Gardening, repairs, cleaning
    - **Transportation**: Rides to appointments, shopping
    - **Technology Help**: Computer assistance, phone setup
    - **Social Support**: Companionship, conversation
    - **Other**: Specify your need
3. Fill in the details:
    - **Title**: Brief description of what you need
    - **Description**: Detailed explanation
    - **Preferred Date/Time**: When you need the help
    - **Duration**: How long the task will take
    - **Location**: Where the help is needed
4. Click **“Submit Request”**.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/43057216-3dac-4417-a0dc-5ce5866ab73a" />

#### Tracking Your Requests

1. Go to **“My Requests”** in your dashboard.
2. View the status of your requests:
    - **Pending**: Waiting for volunteer assignment
    - **Assigned**: A volunteer has been assigned
    - **In Progress**: Help is being provided
    - **Completed**: Service has been finished

### Volunteering Your Time

#### Registering as a Volunteer

1. Click **“Volunteer”** in your dashboard.
2. Select the areas where you can help:
3. Add your availability schedule.
4. Click **“Save Volunteer Profile”**.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/b5429cfd-afdf-4f2b-8626-2d7bc82cd6aa" />

#### Responding to Service Requests

1. Go to **“Available Requests”** in the volunteer section.
2. Browse requests that match your skills.
3. Click on a request to see details.
4. Click **“I Can Help”** to volunteer.
5. Coordinate with the requester to arrange details.

### Using the Chat System

#### Sending Messages or Starting a Phone Call

1. Click **“Messages”** in the sidebar.
2. Click **“New Message”**.
3. Select the recipient(s) (only members of your settlement).
4. Type your message.
5. Click **“Send”**.
    - Your message will be pending approval from the other user.
6. To start a phone call, click the phone icon in the chat window.

#### Receiving Messages

- New messages appear in your inbox.
- You’ll see a notification badge on the Messages icon.
- Click on a message to approve/decline, read, and reply.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/9f9d88b8-5b40-4a4c-b851-a2bd6b1a34e9" />

### Using Accessibility Tools

#### Font Size Adjustment

1. Click the **“Settings”** icon (gear symbol).
2. Select **“Accessibility”**.
3. Choose your preferred font size:
    - **Small**: Default size
    - **Medium**: 20% larger
    - **Large**: 40% larger
    - **Extra Large**: 60% larger

#### Language Selection

1. Click the language selector in the top-right corner.
2. Choose your preferred language:
    - **English**
    - **עברית (Hebrew)**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/c10d9f00-f3dc-4b20-8e35-afa2dfa5f930" />



### ****Notifications****

The Golden Generation platform uses notifications to keep you informed about important updates and activities.  
**Notification types vary slightly depending on your user role (Retiree, Admin, Super Admin).**

### ****Types of Notifications****

- **Event Status Updates**  
    Get notified when an event you created is approved, rejected, edited, or about to start.  
    **_Who receives this:_** Retirees (event creators), Admins (when managing events)
- **Volunteer Opportunities**  
    Be notified when there are new requests that match your volunteer profile.  
    **_Who receives this:_** Retirees
- **Messages**  
    Get a notification for new messages or calls in the chat system.  
    **_Who receives this:_** All users
- **System Announcements**  
    Receive a welcome message when creating an account, and occasional system-wide announcements.  
    **_Who receives this:_** All users

### ****How Notifications Work****

- Notifications appear as **badges or alerts** in the top bar or sidebar of your dashboard.
- Clicking a notification takes you directly to the relevant page (event, request, message, etc.).
- Some notifications may also be sent to your **registered email address**, depending on your account settings.

### ****Managing Notification Preferences****

1. Go to **Settings > Notifications**.
2. Choose which types of notifications you want to receive:
    - In-app notifications
    - Email notifications
3. Save your preferences.

### ****Tips****

- Check your notifications regularly to stay updated on community activities.
- If you are not receiving notifications:
  - Check your **email spam folder**.
  - Review your **notification settings**.

### Settings

The **Settings** menu allows you to personalize your experience and manage your account:

\- **Edit Profile**: Update your personal information, contact details, and profile picture.

\- **Accessibility**: Adjust font size, enable high-contrast mode.

\- **Account Security**: Change your password .

### Support

\- Click on “Support” to access the help center or contact your admin..

### Logout

\- Click “**Logout”** to sign out of your account.

## Admin Guide

## Admin Dashboard Overview

As an admin, you manage your settlement’s community activities. Your dashboard includes:

- **Home Page:** Contains shortcuts to all dashboard features and a recent activity feed for quick access.
- **Upcoming Events:** Create and manage events for your community.
- **Calendar:**
- **Category Management:** Organize and edit event categories.
- **Retiree Management:** View and manage all settlement members with advanced, dynamic filters based on all sign-up fields.
- **Messages**: Community communications and private messages
- **Service Requests:** Assign volunteers to requests and track progress.
- **Volunteers:** Manage and communicate with volunteers.
- **Analytics:** View settlement activity reports and key metrics.
- **Settings:** Manage your account



## Creating Events

### Basic Event Creation

1. Click **“Create Event”** in your dashboard.
2. Fill in the event details:
    - **Title:** Clear, descriptive name (3–100 characters)
    - **Description:** Detailed information about the event (up to 1000 characters)
    - **Category:** Select an appropriate category or add a new one
    - **Starting and Ending Date:** Choose the event date
    - **Starting and Ending Time:** Set start and end times (minimum 30 minutes)
    - **Location:** Venue or meeting point
    - **Maximum Participants:** Set a limit if needed (1–1000 participants)
    - **Image:** Upload a JPG, PNG, GIF, or WebP image (up to 5MB)
3. Click **“Create Event”** to publish.

<img width="435" height="232" alt="image" src="https://github.com/user-attachments/assets/a77baf88-75bc-432a-b5ae-a58e72b76ced" />
<img width="435" height="233" alt="image" src="https://github.com/user-attachments/assets/d1006506-2fb7-4a5b-af1d-c616d5e8bf7c" />

### Advanced Event Settings

- **Prerequisites:** Add requirements for participation (e.g., age, skills)
- **Attachments:** Add relevant documents or images for participants

### Event Categories

- **House party**
- **Lecture**
- **Social event**
- **Trip**
- **Vacation**
- **workshop**

## Managing Events

### Editing Events

1. Go to **“Upcoming Events.”**
2. Find the event you want to edit.
3. Click **“More Info”** and then **“Edit.”**
4. Make your changes.
5. Click **“Save Changes.”**

### Deleting Events

1. Find the event in your list.
2. Click **“More Info”** and then **“Delete Event.”**
3. Confirm the cancellation.

### Event Approval (for Retiree-Created Events)

1. Go to **“Pending Approvals.”**
2. Review the event details.
3. Check if it meets community guidelines.
4. Click **“Approve”** or **“Reject.”**

### Events filtering 

1. Click **“My Events”** to see the events that you created
2. Click **“Past Events”** to see the past events and you can delete them
3. Click on **“All Settlments”** or **“All Category”** to filter by them

### Navigate to Calender

Click on thr Calender icon


<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/95f7ab28-c849-4537-90d3-46c2d2581c98" />


## Category Management

- **Add Category:** Go to the category management screen, click “Add Category,” enter the name and translations, and select a color.
- **Edit Category:** Click “Edit” next to a category, change the name or color, and click “Save.”
- **Delete Category:** Click “Delete” and confirm (ensure no items are associated before deleting).
- **Color Coding:** Each category has a color for easy identification.
- **Multilingual:** Categories support Hebrew (required)and English (required.
![WhatsApp Image 2025-07-23 at 01 16 34_fb9f6ad8](https://github.com/user-attachments/assets/6786919d-88e5-4051-8eeb-314c43863a09)
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/3e9a3c65-9dc5-4d67-b08c-6dc2f68d6c2b" />




## Managing Users

### Viewing User Profiles

1. Go to **“Retiree Management.”**
2. Browse all settlement members.
3. Click on a user to view their profile.
4. Use filters to search by any sign-up field (e.g., age, interests, skills).
5. Click **“Save Filter”** to reuse it later (see **“Load Filters”** list).
![WhatsApp Image 2025-07-23 at 01 20 42_c398184b](https://github.com/user-attachments/assets/7cb3142c-4242-4f7b-ad35-288f0d3fada9)


### User Communication

- **Send announcements** to all settlement members.
- **Contact specific users** for support or information.
- **Coordinate** with volunteers and service requesters.

## Managing Service Requests

### Reviewing Requests

1. Go to **“Service Requests.”**
2. View all pending requests in your settlement.
3. Check request details and requirements.
4. Assess urgency and complexity.

### Assigning Volunteers

1. Click on a service request.
2. View available volunteers with matching skills.
3. Check volunteer availability.
4. Click **“Assign Volunteer.”**
5. Both the requester and volunteer are notified of the assignment.

### Tracking Progress

1. Monitor request status updates.
2. Follow up on completed services.
3. Address any issues or conflicts as needed.

**Smart Matching Algorithm for Service Requests**  
This algorithm connects volunteer requests to registered users, by comparing common fields such as location, skills, availability, and interests.

1. **Field mapping:** The administrator defines which fields in the service requests correspond to the fields in the user profile (for example, Location Location ↔, Skills ↔, Skills).
2. **Dynamic weights:** Each field has a defined weight (level of importance) that can be changed at any time by the manager.
3. **Calculating a conformity score:**
    - A comparison is made between the values of the fields (precise, partial or overlapping match).
    - The result is multiplied by the weight of that field.
    - All weighted scores are added up to an overall matching score.
4. **Top matches:** Users are sorted by score, and the highest match profiles are displayed for each request.

**🛠️ Management options for the administrator:**

1. Set up and update the field mapping.
2. Change the weights of each field at any time.
3. Rematch all current requests with the click of a button.
4. Export the results of the matches.
5. Send a personalized invitation to each user that matches a specific request.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/6ef996cc-bfb4-4297-ac19-2eda4a17d70e" />


## Analytics and Reporting

### Settlement Analytics

1. Go to **“Analytics”** in your dashboard.
2. View key metrics:
    - **Active Users:** Number of engaged members
    - **Event Participation:** Attendance rates
    - **Service Requests:** Types and completion rates
    - **Time Credits:** Total earned and spent

<img width="468" height="203" alt="image" src="https://github.com/user-attachments/assets/a9ca6db5-3f6c-4376-9b19-c21d8bb4234f" />
<img width="468" height="219" alt="image" src="https://github.com/user-attachments/assets/a71b8539-3cb1-4827-9cc8-4ced1e83c64f" />

## Filtering and Searching

### Event Search

1. Use the search bar to find specific events.
2. Apply filters:
    - **Date Range:** Past or future events
    - **Category:** Filter by event type
    - **Location:** Specific venues
    - **Created by Me:** Events you created

### User Search

1. Search for users by name or username.
2. Filter by activity level or volunteer status.
3. Find users with specific skills or interests.

## Volunteering Your Time

### Registering as a Volunteer

1. Click **“Volunteer”** in your dashboard.
2. Select the areas where you can help:
    - **Home Maintenance:** Gardening, repairs, cleaning
    - **Transportation:** Providing rides
    - **Technology Support:** Computer help, phone assistance
    - **Social Support:** Companionship, conversation
    - **Teaching:** Sharing skills and knowledge
3. Add your availability schedule.
4. Click **“Save Volunteer Profile.”**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/71fc746e-312d-4194-ab7e-8748e553b28d" />
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/827486cb-60ff-4608-a746-cb00d1442677" />
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/774ccd66-6a41-4fa2-8bc2-454d3cf40beb" />



### Responding to Service Requests

1. Go to **“Available Requests”** in the volunteer section.
2. Browse requests that match your skills.
3. Click on a request to see details.
4. Click **“Add request”** to volunteer.
5. Coordinate with the requester to arrange details.

## Using the Chat System

### Sending Messages

1. Click **“Messages”** in the sidebar.
2. Click **“New Message” or start a phone call**
3. Select the recipient(s).
4. Type your message.
5. Click **“Send.”**

### Receiving Messages

- New messages appear in your inbox.
- You’ll see a notification badge on the Messages icon.
- Click on a message to read and reply.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/9f9d88b8-5b40-4a4c-b851-a2bd6b1a34e9" />

## Using Accessibility Tools

### Font Size Adjustment

1. Click the **“Settings”** icon (gear symbol).
2. Select **“Accessibility.”**
3. Choose your preferred font size:
    - **Small:** Default size
    - **Medium:** 20% larger
    - **Large:** 40% larger
    - **Extra Large:** 60% larger

### Language Selection

1. Click the language selector in the top-right corner.
2. Choose your preferred language:
    - **English**
    - **עברית (Hebrew)**

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/c10d9f00-f3dc-4b20-8e35-afa2dfa5f930" />


## Super Admin Guide

### Super Admin Dashboard Overview

As a Super Admin, you manage the entire platform across all settlements and communities. Your dashboard includes everything available to admins, plus:

- **Settlement (Community) Management:** Add, edit, activate/deactivate, and upload settlements/communities.
- **Admin (Manager) Management:** Assign, create, edit, and remove community managers.
- **Category Management:** Add, edit, and delete event/service categories with color coding and multilingual support.
- **System-Wide Settings:** Configure platform-wide options and security.
- **Global Analytics:** View statistics and reports for all users, managers, and communities.

<img width="468" height="219" alt="image" src="https://github.com/user-attachments/assets/541dd0e1-9702-464e-95f1-0d5e59cc1b38" />

### 1\. Managing Settlements (Communities)

#### 1.1. Adding or Editing a Settlement

1. Go to **“Settlement Management”**.
2. To add or edit a settlement:
    - **Search** for an existing settlement by name.
    - Click **“Add/Edit”** to add or edit a settlement manually.
    - Or click **“Upload”** to upload a new settlements CSV file (e.g., settlements_list.csv) for bulk updates.
        - Press **“Replace all”** to override the entire list with the uploaded file.
    - Assign a new Admin:

- Enter the manager’s email, username, and phone number.
- The system will:
  - - Create the user in Firebase Auth with a temporary password.
      - Send a password reset email.
      - Create the manager’s profile in Firestore.
      - Assign the “Admin” role and link to the community.

\- Click **“Assign”**.

#### 1.2. Uploading Communities from a CSV File

- Use a structured CSV file with all community details.
- The system will automatically process and add communities to the database.
- Only successfully uploaded communities will be available for manager assignment.

#### 1.3. Managing Community Availability

- **Activate/Deactivate:** Toggle a community’s availability (green = available, red = unavailable).
- **Filter:** View only available or unavailable communities.
- **Delete:** Remove a community from the available list (data is retained in the database; full deletion is not currently available).

#### 1.4. Search and Filter

- Search communities by name.
- Filter by status (available/unavailable).
- View detailed information for each community.

<img width="468" height="270" alt="image" alt="image" src="https://github.com/user-attachments/assets/62bdff62-9a5c-498e-a975-c13c1b8d1b79" />


### 2\. Managing Managers (Admins)

#### 2\. Managing Existing Managers

- Go to **“Admin Management”** or the “Admins” section in **“Settlement Management”**.
- **View:** See a full list of managers with details (name, email, phone, assigned community).
- **Edit:** Update manager details .
- **Delete:** Remove a manager’s assignment (requires confirmation; does not fully delete the manager).
- See assignment status and the number of seniors in each community.

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/5807944e-ea46-456b-84dd-23982b0dd561" />


### 3\. Advanced Visual Display

- **Community Cards:** Each community is shown as a card with status color (green/red) and number of seniors.
- **Visual Indicators:** Colored tags, icons for actions, and quick edit/delete buttons.
- **Detailed Models:** View and edit manager/community details and statistics.

### 4\. Statistics and Reports

- **User Count:** See the number of seniors, active managers, and available communities.
- **Real-Time Reports:** Automatic updates, action history, and immediate display of changes.
- **Global Analytics:** View platform-wide statistics, including:
  - Total registered users
  - Active settlements
  - System-wide event participation

### 5\. Security and Privacy

- **Access Permissions:** Only Super Admins can access these features. Identity verification is required for sensitive actions.
- **Activity Log:** All actions are logged for security.
- **Data Protection:** Confirmation required for sensitive actions, automatic backups, and change history retention.

### 6\. Category Management

- **Add Category:** Go to the category management screen, click “Add Category,” enter the name and translations, and select a color.
- **Edit Category:** Click “Edit” next to a category, change the name or color, and click “Save.”
- **Delete Category:** Click “Delete” and confirm (ensure no items are associated before deleting).
- **Color Coding:** Each category has a color for easy identification.
- **Multilingual:** Categories support Hebrew (required)and English (required.
![WhatsApp Image 2025-07-23 at 01 16 34_fb9f6ad8](https://github.com/user-attachments/assets/6786919d-88e5-4051-8eeb-314c43863a09)
<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/3e9a3c65-9dc5-4d67-b08c-6dc2f68d6c2b" />


### 7\. Additional Features and Limitations

- **File Management:** Use structured CSV files for bulk community management.
- **Responsive Design:** Works on all devices, with easy navigation and clear feedback.
- **Performance:** Fast loading, real-time updates, and system optimization.

## Accessibility Features

### Visual Accessibility

#### Font Size Adjustment

1. Click **“Settings”** → **“Accessibility”**
2. Choose your preferred font size:
    - **Small:** Default size (16px)
    - **Medium:** 20% larger (19px)
    - **Large:** 40% larger (22px)
    - **Extra Large:** 60% larger (26px)

### Language Support

#### Changing Language

1. Click the language selector in the top-right corner
2. Choose your preferred language:
    - **English:** Default language
    - **עברית:** Hebrew with right-to-left support

#### Right-to-Left (RTL) Support

- **Automatic Detection:** Interface adjusts automatically
- **Text Direction:** Text flows correctly for Hebrew
- **Layout Adjustment:** Buttons and menus align properly
- **Number Formatting:** Dates and times display correctly


### Mobile Accessibility

#### Responsive Design

- **Mobile-Friendly:** Works on all device sizes
- **Touch-Friendly:** Large buttons and touch targets
- **Zoom Support:** Pinch to zoom without breaking layout
- **Orientation Support:** Works in portrait and landscape

#### Contact Information

- **Your Settlement Admin:** First point of contact for most issues
- **Platform Support:** Available through the help section
- **Emergency Contact:** For urgent matters, contact your admin directly

#### Support Hours

- **Admin Support:** Available during business hours
- **Platform Support:** 24/7 automated help system
- **Emergency Support:** Available for urgent community matters

#### Before Contacting Support

1. Restart your browser
2. Clear your browser cache
3. Try a different device if possible

## Glossary

### Platform Terms

- **Admin:** Community administrator who manages events and users in a settlement
- **Dashboard:** Your personal homepage showing your activities and options
- **Event:** A community activity or gathering organized through the platform
- **Settlement:** A geographic community or area served by the platform
- **Super Admin:** System administrator who manages the entire platform

### User Roles

- **Retiree:** Community member who participates in events and exchanges services
- **Admin:** Settlement manager who coordinates activities and assists users
- **Super Admin:** Platform administrator who manages the entire system

### Event Terms

- **Category:** Type of event (Social, Educational, Health, etc.)
- **Participant:** Someone who has registered to attend an event
- **Registration:** Process of signing up to attend an event

### Service Terms

- **Service Request:** A request for help from another community member
- **Volunteer:** Someone who offers to provide help or services
- **Assignment:** Process of matching a volunteer with a service request
- **Completion:** When a service has been successfully provided

### Technical Terms

- **Browser:** Software used to access the internet (Chrome, Firefox, Safari, etc.)
- **Cache:** Temporary storage that helps pages load faster
- **Login:** Process of entering your account credentials
- **Password:** Secret code that protects your account
- **Username:** Your unique identifier on the platform

### Accessibility Terms

- **High Contrast:** Display mode that makes text easier to read
- **RTL:** Right-to-left text direction for Hebrew

### Time Banking Terms

## Conclusion

Golden Generation is designed to strengthen community bonds and support retirees through mutual assistance and social engagement. By participating in the time banking system, you can: - **Build Connections:** Meet and interact with other community members - **Share Skills:** Offer your expertise and learn from others - **Stay Active:** Participate in events and activities - **Get Help:** Receive assistance when you need it - **Give Back:** Contribute to your community’s well-being

### Getting the Most from the Platform

1. **Start Small:** Begin with simple activities and build up
2. **Be Active:** Regular participation helps you build relationships
3. **Be Patient:** Building trust takes time
4. **Ask for Help:** Don’t hesitate to contact your admin or other users
5. **Stay Connected:** Check the platform regularly for new opportunities

### Community Guidelines

- **Be Respectful:** Treat all members with kindness and respect
- **Be Reliable:** Show up when you commit to help
- **Be Honest:** Report accurate time spent and received
- **Be Inclusive:** Welcome new members and help them get started
- **Be Safe:** Follow safety guidelines and report any concerns

Remember, this platform is about building a stronger, more connected community where everyone can contribute and benefit. Your participation makes a difference!

For additional support or questions, please contact your settlement administrator or use the help features built into the platform.
# Test Plan – Golden Generation WebApp

**Project Name:** Golden Generation  
**Team Members:**  
- Bayan Zghayer  
- Hala Abu Tair  
- John Abboud  
- Malak Abu Hasan  
- Raghad Muhissen  

**Objective:**  
To define and execute 10+ software test cases (excluding login) to improve confidence in the quality and reliability of the Golden Generation platform.

---

## 10+ Test Cases

## 10 Test Cases

| Test ID   | Test Description                                | Pre Conditions                     | Steps                                                               | Expected Results                                   | Actual Results                                          | Pass/Fail |
|-----------|--------------------------------------------------|------------------------------------|----------------------------------------------------------------------|----------------------------------------------------|---------------------------------------------------------|-----------|
| TC-001    | Volunteer confirms availability                  | Volunteer is assigned to request   | Volunteer clicks "Confirm Availability"                             | Status of request updates to "Confirmed"           | Status updated and visible to admin                     | 🟢 Pass    |
| TC-002    | Admin receives notification on volunteer confirm | Admin is online                    | Volunteer confirms availability                                      | Admin gets real-time notification                  | Notification shown in admin dashboard                   | 🟢 Pass    |
| TC-003    | Admin adds event                                 | Admin logged in                    | Fill event form & click "Add"                                       | Event appears in event list/calendar               | Event saved and visible in calendar                     | 🟢 Pass    |
| TC-004    | SuperAdmin assigns two admins to one settlement  | SuperAdmin logged in               | Assign first admin → Assign second admin to same settlement         | Error shown: “Settlement already has admin”        | System prevents duplicate admin assignment              | 🟢 Pass    |
| TC-005    | SuperAdmin adds settlements                      | SuperAdmin logged in               | Click "Add Settlement" → fill info → Save                           | New settlement appears in Firestore collection     | Settlement added and appears in collection              | 🟢 Pass    |
| TC-006    | Search returns related results                   | Users in DB with relevant data     | Enter keyword (e.g., "health") into search                          | Only matching users/posts shown                    | Mostly relevant results returned                        | 🟢 Pass    |
| TC-007    | Language switch (He/En)                          | System set to Hebrew or English    | Click language switch icon                                          | UI direction changes; texts translated             | Language switched, some labels untranslated             | 🔴 Fail    |
| TC-008    | Compatibility across devices                     | Any mobile device                  | Open app on mobile browser                                          | UI scales properly (no overflow or broken layout)  | Layout adapts correctly on Android & iOS                | 🟢 Pass    |
| TC-009    | Retirees added to admin’s settlement list        | New retiree signs up               | Admin opens dashboard                                               | Retiree listed under their assigned settlement     | Retiree appears under correct settlement                | 🟢 Pass    |
| TC-010    | Delete account                                   | User logged in                     | Click profile → Settings → "Delete Account" → Confirm               | Account deleted and data removed                   | Data deletion fails silently                            | 🔴 Fail    |
| TC-011    | Logout                                           | User is logged in                  | Click "Logout"                                                      | User session ends, redirected to login             | Logged out successfully                                 | 🟢 Pass    |
| TC-012    | Report account                                   | User logged in                     | Click on other user → Report → Choose reason                        | Admin receives report notification                 | Test not run                                             | 🟡 NYT     |
| TC-013    | Send request message                             | Retiree logged in                  | Open a volunteer profile → Click "Send Request"                     | Chat opens or request recorded                     | Request message sent and visible in chat                | 🟢 Pass    |
| TC-014    | Submit service request (self view)               | Retiree logged in                  | Fill request form → Click Submit                                    | Request appears on retiree dashboard               | Request visible under “My Requests”                     | 🟢 Pass    |
| TC-015    | Submit service request (admin view)              | Retiree submits request            | Admin opens “Requests” section                                      | New request appears in pending list                | Test not executed                                        | 🟡 NYT     |

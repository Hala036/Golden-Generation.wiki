<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Golden Generation - User Manual</h1>
<h2>Time Banking P<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Golden Generation - User Manual</h1>
<h2>Time Banking Platform for Community Engagement</h2>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#introduction">Introduction</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#installation-instructions">Installation Instructions</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#user-roles--permissions">User Roles &amp; Permissions</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#retiree-guide">Retiree Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#admin-guide">Admin Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#super-admin-guide">Super Admin Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#accessibility-features">Accessibility Features</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#glossary">Glossary</a></li>
</ol>
<h2>Introduction</h2>
<h3>What is Golden Generation?</h3>
<p>Golden Generation is a web-based time banking platform designed to strengthen community bonds and support retirees through mutual assistance and social engagement. The platform enables community members to exchange services, participate in events, and build meaningful connections.</p>
<h3>The Problem We Solve</h3>
<p>Many retirees face challenges with:</p>
<ul>
<li><strong>Social Isolation</strong>: Limited opportunities to connect with others</li>
<li><strong>Service Access</strong>: Difficulty finding help for daily tasks</li>
<li><strong>Community Engagement</strong>: Lack of structured activities and events</li>
<li><strong>Skill Sharing</strong>: No platform to share valuable life experiences</li>
</ul>
<h3>The Target Audience</h3>
<p><strong>Retirees aged 50 and above</strong> who are looking to stay active, socially engaged, and contribute to their communities through volunteering, events, and shared interests.</p>
<p>Additionally, the platform is also designed for <strong>community administrators and organization staff</strong> who manage retirees, coordinate activities, and oversee settlement-based operations.</p>
<h2>System Requirements</h2>
<p><strong>Software Requirements:</strong></p>
<ul>
<li><strong>Supported Languages:</strong> Hebrew, English</li>
<li><strong>Technologies:</strong>
<ul>
<li>React (Frontend)</li>
<li>Node.js (Backend)</li>
<li>Firebase (Authentication, Database, Storage)</li>
<li>Vite (Development and Build Tool)</li>
<li>JavaScript, TypeScript</li>
<li>HTML, CSS</li>
</ul>
</li>
</ul>
<h2>Installation Instructions</h2>
<h3>Installing Golden Generation to Your Phone (PWA)</h3>
<p>Golden Generation is a Progressive Web App (PWA), which means you can install it to your home screen and use it like a native app — without needing to visit the browser every time.</p>
<h4>📱 iOS (iPhone &amp; iPad)</h4>
<ol>
<li>Open <strong>golden-generation.vercel.app</strong> in <strong>Safari</strong>.</li>
<li>Tap the <strong>Share</strong> icon at the bottom of the screen.</li>
<li>Scroll down and tap <strong>"Add to Home Screen."</strong></li>
<li>Tap <strong>Add</strong> in the top-right corner.</li>
</ol>
<p>The app will now appear on your home screen like any other app.</p>
<h4>🤖 Android</h4>
<ol>
<li>Open <strong>golden-generation.vercel.app</strong> in <strong>Chrome</strong>.</li>
<li>You should see a pop-up at the bottom saying <strong>"Add Golden Generation to Home Screen."</strong>
<ul>
<li>If not, tap the <strong>three-dot menu</strong> (⋮) in the top right corner.</li>
</ul>
</li>
<li>Select <strong>"Install App"</strong> or <strong>"Add to Home Screen."</strong></li>
<li>Confirm when prompted.</li>
</ol>
<p>The app will now be available from your home screen.</p>
<p>💡 <strong>Tip:</strong> Make sure your internet connection is active when installing the app for the first time.</p>
<p><strong>Link to the web application</strong>: https://golden-generation.vercel.app/login</p>
<h2>User Roles &amp; Permissions</h2>

Feature | Retiree | Admin | Super Admin
-- | -- | -- | --
Profile Management | ✅ View & Edit Own | ✅ View All in Settlement | ✅ View All System-wide
Event Participation | ✅ Join Events | ✅ Create/Edit Events | ✅ Create/Edit All Events
Event Creation | ❌ | ✅ Settlement Events | ✅ All Events
Volunteer Registration | ✅ Register as Volunteer | ✅ Assign Volunteers | ✅ Assign All Volunteers
Service Requests | ✅ Submit Requests | ✅ Manage Settlement Requests | ✅ Manage All Requests
User Management | ❌ | ✅ View Settlement Users | ✅ Manage All Users
Settlement Management | ❌ | ❌ | ✅ Add/Remove Settlements
Analytics | ❌ | ✅ Settlement Analytics | ✅ System-wide Analytics
System Settings | ❌ | ❌ | ✅ Configure Platform


<ul>
<li><strong>Editing/Deleting</strong>: You can only edit or delete events you created.</li>
<li><strong>Joining/Leaving</strong>: You can join or leave any event that is open for registration (You will see a "<strong>joined</strong>" badge on the event card that you have joined).</li>
<li><strong>Category Management</strong>: Only managers can create new categories or assign custom colors.</li>
</ul>
<h4>7. Example Event Categories</h4>
<ul>
<li><strong>House party</strong></li>
<li><strong>Lecture</strong></li>
<li><strong>Social event</strong></li>
<li><strong>Trip</strong></li>
<li><strong>Vacation</strong></li>
<li><strong>Workshop</strong></li>
</ul>
<p>All categories are available in Hebrew and English.</p>
<h4>8. Tips</h4>
<ul>
<li><strong>Check your calendar regularly</strong> for new events and updates.</li>
<li><strong>Join early</strong>: Some events have limited spots.</li>
<li><strong>Contact your manager</strong> if you want a new event category or have questions about event approval.</li>
</ul>
<h3>Retiree Search &amp; Filter</h3>
<h4>Viewing Retiree Profiles</h4>
<ol>
<li>Go to <strong>"Retiree Search"</strong> from the main menu.</li>
<li>Browse the list of all retirees from your <strong>settlement</strong> (excluding yourself).</li>
<li>Click on a retiree to view their <strong>full profile</strong>.</li>
<li>The profile includes name, age, gender, previous job title, interests, and hobbies.</li>
<li>Click <strong>"Send Message"</strong> to contact the retiree directly.</li>
</ol>
<h4>Filtering Retirees</h4>
<ol>
<li>Use the <strong>filter options</strong> at the top of the screen:
<ul>
<li><strong>Interests</strong> (multi-select)</li>
<li><strong>Job Titles</strong> (multi-select)</li>
</ul>
</li>
<li>You can filter by one or more fields.</li>
<li>The list updates <strong>automatically in real-time</strong> based on your selections.</li>
</ol>
<h4>Filtering Logic</h4>
<ul>
<li>If you select <strong>interests or job titles</strong> as well, only retirees who match <strong>all selected filters</strong> will be shown.</li>
</ul>
<p><strong>Example</strong></p>
<p>If you choose:</p>
<ul>
<li>Interests: "Gardening", "Reading"</li>
<li>Job Title: "Teacher"</li>
</ul>
<p>Only retirees from your settlement who have at least one of the selected <strong>interests</strong>, <strong>and</strong> the job title "Teacher" will appear.</p>
<h3>Support</h3>
<p>If you need assistance, click on "Support" in the sidebar to contact your community administrator.</p>
<h3>Requesting Help</h3>
<h4>Submitting a Service Request</h4>
<ol>
<li>Click <strong>"Request Help"</strong> in your dashboard.</li>
<li>Select the type of service you need:
<ul>
<li><strong>Home Maintenance</strong>: Gardening, repairs, cleaning</li>
<li><strong>Transportation</strong>: Rides to appointments, shopping</li>
<li><strong>Technology Help</strong>: Computer assistance, phone setup</li>
<li><strong>Social Support</strong>: Companionship, conversation</li>
<li><strong>Other</strong>: Specify your need</li>
</ul>
</li>
<li>Fill in the details:
<ul>
<li><strong>Title</strong>: Brief description of what you need</li>
<li><strong>Description</strong>: Detailed explanation</li>
<li><strong>Preferred Date/Time</strong>: When you need the help</li>
<li><strong>Duration</strong>: How long the task will take</li>
<li><strong>Location</strong>: Where the help is needed</li>
</ul>
</li>
<li>Click <strong>"Submit Request"</strong>.</li>
</ol>
<h4>Tracking Your Requests</h4>
<ol>
<li>Go to <strong>"My Requests"</strong> in your dashboard.</li>
<li>View the status of your requests:
<ul>
<li><strong>Pending</strong>: Waiting for volunteer assignment</li>
<li><strong>Assigned</strong>: A volunteer has been assigned</li>
<li><strong>In Progress</strong>: Help is being provided</li>
<li><strong>Completed</strong>: Service has been finished</li>
</ul>
</li>
</ol>
<h3>Volunteering Your Time</h3>
<h4>Registering as a Volunteer</h4>
<ol>
<li>Click <strong>"Volunteer"</strong> in your dashboard.</li>
<li>Select the areas where you can help.</li>
<li>Add your availability schedule.</li>
<li>Click <strong>"Save Volunteer Profile"</strong>.</li>
</ol>
<h4>Responding to Service Requests</h4>
<ol>
<li>Go to <strong>"Available Requests"</strong> in the volunteer section.</li>
<li>Browse requests that match your skills.</li>
<li>Click on a request to see details.</li>
<li>Click <strong>"I Can Help"</strong> to volunteer.</li>
<li>Coordinate with the requester to arrange details.</li>
</ol>
<h3>Using the Chat System</h3>
<h4>Sending Messages or Starting a Phone Call</h4>
<ol>
<li>Click <strong>"Messages"</strong> in the sidebar.</li>
<li>Click <strong>"New Message"</strong>.</li>
<li>Select the recipient(s) (only members of your settlement).</li>
<li>Type your message.</li>
<li>Click <strong>"Send"</strong>.
<ul>
<li>Your message will be pending approval from the other user.</li>
</ul>
</li>
<li>To start a phone call, click the phone icon in the chat window.</li>
</ol>
<h4>Receiving Messages</h4>
<ul>
<li>New messages appear in your inbox.</li>
<li>You'll see a notification badge on the Messages icon.</li>
<li>Click on a message to approve/decline, read, and reply.</li>
</ul>
<h3>Using Accessibility Tools</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click the <strong>"Settings"</strong> icon (gear symbol).</li>
<li>Select <strong>"Accessibility"</strong>.</li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size</li>
<li><strong>Medium</strong>: 20% larger</li>
<li><strong>Large</strong>: 40% larger</li>
<li><strong>Extra Large</strong>: 60% larger</li>
</ul>
</li>
</ol>
<h4>Language Selection</h4>
<ol>
<li>Click the language selector in the top-right corner.</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong></li>
<li><strong>עברית (Hebrew)</strong></li>
</ul>
</li>
</ol>
<h3>Notifications</h3>
<p>The Golden Generation platform uses notifications to keep you informed about important updates and activities. Notification types vary slightly depending on your user role (Retiree, Admin, Super Admin).</p>
<h4>Types of Notifications</h4>
<ul>
<li><strong>Event Status Updates</strong>: Get notified when an event you created is approved, rejected, edited, or about to start. <em>(Who receives this: Retirees (event creators), Admins (when managing events))</em></li>
<li><strong>Volunteer Opportunities</strong>: Be notified when there are new requests that match your volunteer profile. <em>(Who receives this: Retirees)</em></li>
<li><strong>Messages</strong>: Get a notification for new messages or calls in the chat system. <em>(Who receives this: All users)</em></li>
<li><strong>System Announcements</strong>: Receive a welcome message when creating an account, and occasional system-wide announcements. <em>(Who receives this: All users)</em></li>
</ul>
<h4>How Notifications Work</h4>
<ul>
<li>Notifications appear as <strong>badges or alerts</strong> in the top bar or sidebar of your dashboard.</li>
<li>Clicking a notification takes you directly to the relevant page (event, request, message, etc.).</li>
<li>Some notifications may also be sent to your <strong>registered email address</strong>, depending on your account settings.</li>
</ul>
<h4>Managing Notification Preferences</h4>
<ol>
<li>Go to <strong>Settings &gt; Notifications</strong>.</li>
<li>Choose which types of notifications you want to receive:
<ul>
<li>In-app notifications</li>
<li>Email notifications</li>
</ul>
</li>
<li>Save your preferences.</li>
</ol>
<h4>Tips</h4>
<ul>
<li>Check your notifications regularly to stay updated on community activities.</li>
<li>If you are not receiving notifications:
<ul>
<li>Check your <strong>email spam folder</strong>.</li>
<li>Review your <strong>notification settings</strong>.</li>
</ul>
</li>
</ul>
<h3>Settings</h3>
<p>The <strong>Settings</strong> menu allows you to personalize your experience and manage your account:</p>
<ul>
<li><strong>Edit Profile</strong>: Update your personal information, contact details, and profile picture.</li>
<li><strong>Accessibility</strong>: Adjust font size, enable high-contrast mode.</li>
<li><strong>Account Security</strong>: Change your password.</li>
</ul>
<h3>Support</h3>
<p>Click on "Support" to access the help center or contact your admin.</p>
<h3>Logout</h3>
<p>Click <strong>"Logout"</strong> to sign out of your account.</p>
<h2>Admin Guide</h2>
<h3>Admin Dashboard Overview</h3>
<p>As an admin, you manage your settlement's community activities. Your dashboard includes:</p>
<ul>
<li><strong>Home Page</strong>: Contains shortcuts to all dashboard features and a recent activity feed for quick access.</li>
<li><strong>Upcoming Events</strong>: Create and manage events for your community.</li>
<li><strong>Calendar</strong>: View and manage event schedules</li>
<li><strong>Category Management</strong>: Organize and edit event categories.</li>
<li><strong>Retiree Management</strong>: View and manage all settlement members with advanced, dynamic filters based on all sign-up fields.</li>
<li><strong>Messages</strong>: Community communications and private messages</li>
<li><strong>Service Requests</strong>: Assign volunteers to requests and track progress.</li>
<li><strong>Volunteers</strong>: Manage and communicate with volunteers.</li>
<li><strong>Analytics</strong>: View settlement activity reports and key metrics.</li>
<li><strong>Settings</strong>: Manage your account</li>
</ul>
<h3>Creating Events</h3>
<h4>Basic Event Creation</h4>
<ol>
<li>Click <strong>"Create Event"</strong> in your dashboard.</li>
<li>Fill in the event details:
<ul>
<li><strong>Title</strong>: Clear, descriptive name (3–100 characters)</li>
<li><strong>Description</strong>: Detailed information about the event (up to 1000 characters)</li>
<li><strong>Category</strong>: Select an appropriate category or add a new one</li>
<li><strong>Starting and Ending Date</strong>: Choose the event date</li>
<li><strong>Starting and Ending Time</strong>: Set start and end times (minimum 30 minutes)</li>
<li><strong>Location</strong>: Venue or meeting point</li>
<li><strong>Maximum Participants</strong>: Set a limit if needed (1–1000 participants)</li>
<li><strong>Image</strong>: Upload a JPG, PNG, GIF, or WebP image (up to 5MB)</li>
</ul>
</li>
<li>Click <strong>"Create Event"</strong> to publish.</li>
</ol>
<h4>Advanced Event Settings</h4>
<ul>
<li><strong>Prerequisites</strong>: Add requirements for participation (e.g., age, skills)</li>
<li><strong>Attachments</strong>: Add relevant documents or images for participants</li>
</ul>
<h4>Event Categories</h4>
<ul>
<li><strong>House party</strong></li>
<li><strong>Lecture</strong></li>
<li><strong>Social event</strong></li>
<li><strong>Trip</strong></li>
<li><strong>Vacation</strong></li>
<li><strong>Workshop</strong></li>
</ul>
<h3>Managing Events</h3>
<h4>Editing Events</h4>
<ol>
<li>Go to <strong>"Upcoming Events."</strong></li>
<li>Find the event you want to edit.</li>
<li>Click <strong>"Edit."</strong></li>
<li>Make your changes.</li>
<li>Click <strong>"Save Changes."</strong></li>
</ol>
<h4>Deleting Events</h4>
<ol>
<li>Find the event in your list.</li>
<li>Click <strong>"Delete Event."</strong></li>
<li>Confirm the cancellation.</li>
</ol>
<h4>Event Approval (for Retiree-Created Events)</h4>
<ol>
<li>Go to <strong>"Pending Approvals."</strong></li>
<li>Review the event details.</li>
<li>Check if it meets community guidelines.</li>
<li>Click <strong>"Approve"</strong> or <strong>"Reject."</strong></li>
</ol>
<h3>Managing Users</h3>
<h4>Viewing User Profiles</h4>
<ol>
<li>Go to <strong>"Retiree Management."</strong></li>
<li>Browse all settlement members.</li>
<li>Click on a user to view their profile.</li>
<li>Use filters to search by any sign-up field (e.g., age, interests, skills).</li>
<li>Click <strong>"Save Filter"</strong> to reuse it later (see <strong>"Load Filters"</strong> list).</li>
</ol>
<h4>User Communication</h4>
<ul>
<li><strong>Send announcements</strong> to all settlement members.</li>
<li><strong>Contact specific users</strong> for support or information.</li>
<li><strong>Coordinate</strong> with volunteers and service requesters.</li>
</ul>
<h3>Managing Service Requests</h3>
<h4>Reviewing Requests</h4>
<ol>
<li>Go to <strong>"Service Requests."</strong></li>
<li>View all pending requests in your settlement.</li>
<li>Check request details and requirements.</li>
<li>Assess urgency and complexity.</li>
</ol>
<h4>Assigning Volunteers</h4>
<ol>
<li>Click on a service request.</li>
<li>View available volunteers with matching skills.</li>
<li>Check volunteer availability.</li>
<li>Click <strong>"Assign Volunteer."</strong></li>
<li>Both the requester and volunteer are notified of the assignment.</li>
</ol>
<h4>Tracking Progress</h4>
<ol>
<li>Monitor request status updates.</li>
<li>Follow up on completed services.</li>
<li>Address any issues or conflicts as needed.</li>
</ol>
<h4>Smart Matching Algorithm for Service Requests</h4>
<p>This algorithm connects volunteer requests to registered users, by comparing common fields such as location, skills, availability, and interests.</p>
<ol>
<li><strong>Field mapping</strong>: The administrator defines which fields in the service requests correspond to the fields in the user profile (for example, Location ↔ Location, Skills ↔ Skills).</li>
<li><strong>Dynamic weights</strong>: Each field has a defined weight (level of importance) that can be changed at any time by the manager.</li>
<li><strong>Calculating a conformity score</strong>:
<ul>
<li>A comparison is made between the values of the fields (precise, partial or overlapping match).</li>
<li>The result is multiplied by the weight of that field.</li>
<li>All weighted scores are added up to an overall matching score.</li>
</ul>
</li>
<li><strong>Top matches</strong>: Users are sorted by score, and the highest match profiles are displayed for each request.</li>
</ol>
<p><strong>🛠️ Management options for the administrator:</strong></p>
<ol>
<li>Set up and update the field mapping.</li>
<li>Change the weights of each field at any time.</li>
<li>Rematch all current requests with the click of a button.</li>
<li>Export the results of the matches.</li>
<li>Send a personalized invitation to each user that matches a specific request.</li>
</ol>
<h3>Analytics and Reporting</h3>
<h4>Settlement Analytics</h4>
<ol>
<li>Go to <strong>"Analytics"</strong> in your dashboard.</li>
<li>View key metrics:
<ul>
<li><strong>Active Users</strong>: Number of engaged members</li>
<li><strong>Event Participation</strong>: Attendance rates</li>
<li><strong>Service Requests</strong>: Types and completion rates</li>
<li><strong>Time Credits</strong>: Total earned and spent</li>
</ul>
</li>
</ol>
<h3>Filtering and Searching</h3>
<h4>Event Search</h4>
<ol>
<li>Use the search bar to find specific events.</li>
<li>Apply filters:
<ul>
<li><strong>Date Range</strong>: Past or future events</li>
<li><strong>Category</strong>: Filter by event type</li>
<li><strong>Location</strong>: Specific venues</li>
<li><strong>Created by Me</strong>: Events you created</li>
</ul>
</li>
</ol>
<h4>User Search</h4>
<ol>
<li>Search for users by name or username.</li>
<li>Filter by activity level or volunteer status.</li>
<li>Find users with specific skills or interests.</li>
</ol>
<h3>Volunteering Your Time</h3>
<h4>Registering as a Volunteer</h4>
<ol>
<li>Click <strong>"Volunteer"</strong> in your dashboard.</li>
<li>Select the areas where you can help:
<ul>
<li><strong>Home Maintenance</strong>: Gardening, repairs, cleaning</li>
<li><strong>Transportation</strong>: Providing rides</li>
<li><strong>Technology Support</strong>: Computer help, phone assistance</li>
<li><strong>Social Support</strong>: Companionship, conversation</li>
<li><strong>Teaching</strong>: Sharing skills and knowledge</li>
</ul>
</li>
<li>Add your availability schedule.</li>
<li>Click <strong>"Save Volunteer Profile."</strong></li>
</ol>
<h4>Responding to Service Requests</h4>
<ol>
<li>Go to <strong>"Available Requests"</strong> in the volunteer section.</li>
<li>Browse requests that match your skills.</li>
<li>Click on a request to see details.</li>
<li>Click <strong>"Add request"</strong> to volunteer.</li>
<li>Coordinate with the requester to arrange details.</li>
</ol>
<h3>Using the Chat System</h3>
<h4>Sending Messages</h4>
<ol>
<li>Click <strong>"Messages"</strong> in the sidebar.</li>
<li>Click <strong>"New Message" or start a phone call</strong></li>
<li>Select the recipient(s).</li>
<li>Type your message.</li>
<li>Click <strong>"Send."</strong></li>
</ol>
<h4>Receiving Messages</h4>
<ul>
<li>New messages appear in your inbox.</li>
<li>You'll see a notification badge on the Messages icon.</li>
<li>Click on a message to read and reply.</li>
</ul>
<h3>Using Accessibility Tools</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click the <strong>"Settings"</strong> icon (gear symbol).</li>
<li>Select <strong>"Accessibility."</strong></li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size</li>
<li><strong>Medium</strong>: 20% larger</li>
<li><strong>Large</strong>: 40% larger</li>
<li><strong>Extra Large</strong>: 60% larger</li>
</ul>
</li>
</ol>
<h4>Language Selection</h4>
<ol>
<li>Click the language selector in the top-right corner.</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong></li>
<li><strong>עברית (Hebrew)</strong></li>
</ul>
</li>
</ol>
<h2>Super Admin Guide</h2>
<h3>Super Admin Dashboard Overview</h3>
<p>As a Super Admin, you manage the entire platform across all settlements and communities. Your dashboard includes everything available to admins, plus:</p>
<ul>
<li><strong>Settlement (Community) Management</strong>: Add, edit, activate/deactivate, and upload settlements/communities.</li>
<li><strong>Admin (Manager) Management</strong>: Assign, create, edit, and remove community managers.</li>
<li><strong>Category Management</strong>: Add, edit, and delete event/service categories with color coding and multilingual support.</li>
<li><strong>System-Wide Settings</strong>: Configure platform-wide options and security.</li>
<li><strong>Global Analytics</strong>: View statistics and reports for all users, managers, and communities.</li>
</ul>
<h3>1. Managing Settlements (Communities)</h3>
<h4>1.1. Adding or Editing a Settlement</h4>
<ol>
<li>Go to <strong>"Settlement Management"</strong>.</li>
<li>To add or edit a settlement:
<ul>
<li><strong>Search</strong> for an existing settlement by name.</li>
<li>Click <strong>"Add/Edit"</strong> to add or edit a settlement manually.</li>
<li>Or click <strong>"Upload"</strong> to upload a new settlements CSV file (e.g., <code>settlements_list.csv</code>) for bulk updates.
<ul>
<li>Press <strong>"Replace all"</strong> to override the entire list with the uploaded file.</li>
</ul>
</li>
<li>Assign a new Admin:
<ul>
<li>Enter the manager's email, username, and phone number.</li>
<li>The system will:
<ul>
<li>Create the user in Firebase Auth with a temporary password.</li>
<li>Send a password reset email.</li>
<li>Create the manager's profile in Firestore.</li>
<li>Assign the "Admin" role and link to the community.</li>
</ul>
</li>
<li>Click <strong>"Assign"</strong>.</li>
</ul>
</li>
</ul>
</li>
</ol>
<h4>1.2. Uploading Communities from a CSV File</h4>
<ul>
<li>Use a structured CSV file with all community details.</li>
<li>The system will automatically process and add communities to the database.</li>
<li>Only successfully uploaded communities will be available for manager assignment.</li>
</ul>
<h4>1.3. Managing Community Availability</h4>
<ul>
<li><strong>Activate/Deactivate</strong>: Toggle a community's availability (green = available, red = unavailable).</li>
<li><strong>Filter</strong>: View only available or unavailable communities.</li>
<li><strong>Delete</strong>: Remove a community from the available list (data is retained in the database; full deletion is not currently available).</li>
</ul>
<h4>1.4. Search and Filter</h4>
<ul>
<li>Search communities by name.</li>
<li>Filter by status (available/unavailable).</li>
<li>View detailed information for each community.</li>
</ul>
<h3>2. Managing Managers (Admins)</h3>
<h4>Managing Existing Managers</h4>
<ul>
<li>Go to <strong>"Admin Management"</strong> or the "Admins" section in <strong>"Settlement Management"</strong>.</li>
<li><strong>View</strong>: See a full list of managers with details (name, email, phone, assigned community).</li>
<li><strong>Edit</strong>: Update manager details.</li>
<li><strong>Delete</strong>: Remove a manager's assignment (requires confirmation; does not fully delete the manager).</li>
<li>See assignment status and the number of seniors in each community.</li>
</ul>
<h3>3. Advanced Visual Display</h3>
<ul>
<li><strong>Community Cards</strong>: Each community is shown as a card with status color (green/red) and number of seniors.</li>
<li><strong>Visual Indicators</strong>: Colored tags, icons for actions, and quick edit/delete buttons.</li>
<li><strong>Detailed Models</strong>: View and edit manager/community details and statistics.</li>
</ul>
<h3>4. Statistics and Reports</h3>
<ul>
<li><strong>User Count</strong>: See the number of seniors, active managers, and available communities.</li>
<li><strong>Real-Time Reports</strong>: Automatic updates, action history, and immediate display of changes.</li>
<li><strong>Global Analytics</strong>: View platform-wide statistics, including:
<ul>
<li>Total registered users</li>
<li>Active settlements</li>
<li>System-wide event participation</li>
</ul>
</li>
</ul>
<h3>5. Security and Privacy</h3>
<ul>
<li><strong>Access Permissions</strong>: Only Super Admins can access these features. Identity verification is required for sensitive actions.</li>
<li><strong>Activity Log</strong>: All actions are logged for security.</li>
<li><strong>Data Protection</strong>: Confirmation required for sensitive actions, automatic backups, and change history retention.</li>
</ul>
<h3>6. Category Management</h3>
<ul>
<li><strong>Add Category</strong>: Go to the category management screen, click "Add Category," enter the name and translations, and select a color.</li>
<li><strong>Edit Category</strong>: Click "Edit" next to a category, change the name or color, and click "Save."</li>
<li><strong>Delete Category</strong>: Click "Delete" and confirm (ensure no items are associated before deleting).</li>
<li><strong>Color Coding</strong>: Each category has a color for easy identification.</li>
<li><strong>Multilingual</strong>: Categories support Hebrew (required) and English (required).</li>
</ul>
<h3>7. Additional Features and Limitations</h3>
<ul>
<li><strong>File Management</strong>: Use structured CSV files for bulk community management.</li>
<li><strong>Responsive Design</strong>: Works on all devices, with easy navigation and clear feedback.</li>
<li><strong>Performance</strong>: Fast loading, real-time updates, and system optimization.</li>
</ul>
<h2>Accessibility Features</h2>
<h3>Visual Accessibility</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click <strong>"Settings"</strong> → <strong>"Accessibility"</strong></li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size (16px)</li>
<li><strong>Medium</strong>: 20% larger (19px)</li>
<li><strong>Large</strong>: 40% larger (22px)</li>
<li><strong>Extra Large</strong>: 60% larger (26px)</li>
</ul>
</li>
</ol>
<h3>Language Support</h3>
<h4>Changing Language</h4>
<ol>
<li>Click the language selector in the top-right corner</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong>: Default language</li>
<li><strong>עברית</strong>: Hebrew with right-to-left support</li>
</ul>
</li>
</ol>
<h4>Right-to-Left (RTL) Support</h4>
<ul>
<li><strong>Automatic Detection</strong>: Interface adjusts automatically</li>
<li><strong>Text Direction</strong>: Text flows correctly for Hebrew</li>
<li><strong>Layout Adjustment</strong>: Buttons and menus align properly</li>
<li><strong>Number Formatting</strong>: Dates and times display correctly</li>
</ul>
<h3>Mobile Accessibility</h3>
<h4>Responsive Design</h4>
<ul>
<li><strong>Mobile-Friendly</strong>: Works on all device sizes</li>
<li><strong>Touch-Friendly</strong>: Large buttons and touch targets</li>
<li><strong>Zoom Support</strong>: Pinch to zoom without breaking layout</li>
<li><strong>Orientation Support</strong>: Works in portrait and landscape</li>
</ul>
<h4>Contact Information</h4>
<ul>
<li><strong>Your Settlement Admin</strong>: First point of contact for most issues</li>
<li><strong>Platform Support</strong>: Available through the help section</li>
<li><strong>Emergency Contact</strong>: For urgent matters, contact your admin directly</li>
</ul>
<h4>Support Hours</h4>
<ul>
<li><strong>Admin Support</strong>: Available during business hours</li>
<li><strong>Platform Support</strong>: 24/7 automated help system</li>
<li><strong>Emergency Support</strong>: Available for urgent community matters</li>
</ul>
<h4>Before Contacting Support</h4>
<ol>
<li>Restart your browser</li>
<li>Clear your browser cache</li>
<li>Try a different device if possible</li>
</ol>
<h2>Glossary</h2>
<h3>Platform Terms</h3>
<ul>
<li><strong>Admin</strong>: Community administrator who manages events and users in a settlement</li>
<li><strong>Dashboard</strong>: Your personal homepage showing your activities and options</li>
<li><strong>Event</strong>: A community activity or gathering organized through the platform</li>
<li><strong>Settlement</strong>: A geographic community or area served by the platform</li>
<li><strong>Super Admin</strong>: System administrator who manages the entire platform</li>
</ul>
<h3>User Roles</h3>
<ul>
<li><strong>Retiree</strong>: Community member who participates in events and exchanges services</li>
<li><strong>Admin</strong>: Settlement manager who coordinates activities and assists users</li>
<li><strong>Super Admin</strong>: Platform administrator who manages the entire system</li>
</ul>
<h3>Event Terms</h3>
<ul>
<li><strong>Category</strong>: Type of event (Social, Educational, Health, etc.)</li>
<li><strong>Participant</strong>: Someone who has registered to attend an event</li>
<li><strong>Registration</strong>: Process of signing up to attend an event</li>
</ul>
<h3>Service Terms</h3>
<ul>
<li><strong>Service Request</strong>: A request for help from another community member</li>
<li><strong>Volunteer</strong>: Someone who offers to provide help or services</li>
<li><strong>Assignment</strong>: Process of matching a volunteer with a service request</li>
<li><strong>Completion</strong>: When a service has been successfully provided</li>
</ul>
<h3>Technical Terms</h3>
<ul>
<li><strong>Browser</strong>: Software used to access the internet (Chrome, Firefox, Safari, etc.)</li>
<li><strong>Cache</strong>: Temporary storage that helps pages load faster</li>
<li><strong>Login</strong>: Process of entering your account credentials</li>
<li><strong>Password</strong>: Secret code that protects your account</li>
<li><strong>Username</strong>: Your unique identifier on the platform</li>
</ul>
<h3>Accessibility Terms</h3>
<ul>
<li><strong>High Contrast</strong>: Display mode that makes text easier to read</li>
<li><strong>RTL</strong>: Right-to-left text direction for Hebrew</li>
</ul>
<h3>Time Banking Terms</h3>
<p><em>Note: Time Banking terms section appears to be incomplete in the original document</em></p>
<h2>Conclusion</h2>
<p>Golden Generation is designed to strengthen community bonds and support retirees through mutual assistance and social engagement. By participating in the time banking system, you can:</p>
<ul>
<li><strong>Build Connections</strong>: Meet and interact with other community members</li>
<li><strong>Share Skills</strong>: Offer your expertise and learn from others</li>
<li><strong>Stay Active</strong>: Participate in events and activities</li>
<li><strong>Get Help</strong>: Receive assistance when you need it</li>
<li><strong>Give Back</strong>: Contribute to your community's well-being</li>
</ul>
<h3>Getting the Most from the Platform</h3>
<ol>
<li><strong>Start Small</strong>: Begin with simple activities and build up</li>
<li><strong>Be Active</strong>: Regular participation helps you build relationships</li>
<li><strong>Be Patient</strong>: Building trust takes time</li>
<li><strong>Ask for Help</strong>: Don't hesitate to contact your admin or other users</li>
<li><strong>Stay Connected</strong>: Check the platform regularly for new opportunities</li>
</ol>
<h3>Community Guidelines</h3>
<ul>
<li><strong>Be Respectful</strong>: Treat all members with kindness and respect</li>
<li><strong>Be Reliable</strong>: Show up when you commit to help</li>
<li><strong>Be Honest</strong>: Report accurate time spent and received</li>
<li><strong>Be Inclusive</strong>: Welcome new members and help them get started</li>
<li><strong>Be Safe</strong>: Follow safety guidelines an</li>
</ul></body></html><!--EndFragment-->
</body>
</html>latform for Community Engagement</h2>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#introduction">Introduction</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#installation-instructions">Installation Instructions</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#user-roles--permissions">User Roles &amp; Permissions</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#retiree-guide">Retiree Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#admin-guide">Admin Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#super-admin-guide">Super Admin Guide</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#accessibility-features">Accessibility Features</a></li>
<li><a href="https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#glossary">Glossary</a></li>
</ol>
<h2>Introduction</h2>
<h3>What is Golden Generation?</h3>
<p>Golden Generation is a web-based time banking platform designed to strengthen community bonds and support retirees through mutual assistance and social engagement. The platform enables community members to exchange services, participate in events, and build meaningful connections.</p>
<h3>The Problem We Solve</h3>
<p>Many retirees face challenges with:</p>
<ul>
<li><strong>Social Isolation</strong>: Limited opportunities to connect with others</li>
<li><strong>Service Access</strong>: Difficulty finding help for daily tasks</li>
<li><strong>Community Engagement</strong>: Lack of structured activities and events</li>
<li><strong>Skill Sharing</strong>: No platform to share valuable life experiences</li>
</ul>
<h3>The Target Audience</h3>
<p><strong>Retirees aged 50 and above</strong> who are looking to stay active, socially engaged, and contribute to their communities through volunteering, events, and shared interests.</p>
<p>Additionally, the platform is also designed for <strong>community administrators and organization staff</strong> who manage retirees, coordinate activities, and oversee settlement-based operations.</p>
<h2>System Requirements</h2>
<p><strong>Software Requirements:</strong></p>
<ul>
<li><strong>Supported Languages:</strong> Hebrew, English</li>
<li><strong>Technologies:</strong>
<ul>
<li>React (Frontend)</li>
<li>Node.js (Backend)</li>
<li>Firebase (Authentication, Database, Storage)</li>
<li>Vite (Development and Build Tool)</li>
<li>JavaScript, TypeScript</li>
<li>HTML, CSS</li>
</ul>
</li>
</ul>
<h2>Installation Instructions</h2>
<h3>Installing Golden Generation to Your Phone (PWA)</h3>
<p>Golden Generation is a Progressive Web App (PWA), which means you can install it to your home screen and use it like a native app — without needing to visit the browser every time.</p>
<h4>📱 iOS (iPhone &amp; iPad)</h4>
<ol>
<li>Open <strong>golden-generation.vercel.app</strong> in <strong>Safari</strong>.</li>
<li>Tap the <strong>Share</strong> icon at the bottom of the screen.</li>
<li>Scroll down and tap <strong>"Add to Home Screen."</strong></li>
<li>Tap <strong>Add</strong> in the top-right corner.</li>
</ol>
<p>The app will now appear on your home screen like any other app.</p>
<h4>🤖 Android</h4>
<ol>
<li>Open <strong>golden-generation.vercel.app</strong> in <strong>Chrome</strong>.</li>
<li>You should see a pop-up at the bottom saying <strong>"Add Golden Generation to Home Screen."</strong>
<ul>
<li>If not, tap the <strong>three-dot menu</strong> (⋮) in the top right corner.</li>
</ul>
</li>
<li>Select <strong>"Install App"</strong> or <strong>"Add to Home Screen."</strong></li>
<li>Confirm when prompted.</li>
</ol>
<p>The app will now be available from your home screen.</p>
<p>💡 <strong>Tip:</strong> Make sure your internet connection is active when installing the app for the first time.</p>
<p><strong>Link to the web application</strong>: https://golden-generation.vercel.app/login</p>
<h2>User Roles &amp; Permissions</h2>

Feature | Retiree | Admin | Super Admin
-- | -- | -- | --
Profile Management | ✅ View & Edit Own | ✅ View All in Settlement | ✅ View All System-wide
Event Participation | ✅ Join Events | ✅ Create/Edit Events | ✅ Create/Edit All Events
Event Creation | ❌ | ✅ Settlement Events | ✅ All Events
Volunteer Registration | ✅ Register as Volunteer | ✅ Assign Volunteers | ✅ Assign All Volunteers
Service Requests | ✅ Submit Requests | ✅ Manage Settlement Requests | ✅ Manage All Requests
User Management | ❌ | ✅ View Settlement Users | ✅ Manage All Users
Settlement Management | ❌ | ❌ | ✅ Add/Remove Settlements
Analytics | ❌ | ✅ Settlement Analytics | ✅ System-wide Analytics
System Settings | ❌ | ❌ | ✅ Configure Platform


<ul>
<li><strong>Editing/Deleting</strong>: You can only edit or delete events you created.</li>
<li><strong>Joining/Leaving</strong>: You can join or leave any event that is open for registration (You will see a "<strong>joined</strong>" badge on the event card that you have joined).</li>
<li><strong>Category Management</strong>: Only managers can create new categories or assign custom colors.</li>
</ul>
<h4>7. Example Event Categories</h4>
<ul>
<li><strong>House party</strong></li>
<li><strong>Lecture</strong></li>
<li><strong>Social event</strong></li>
<li><strong>Trip</strong></li>
<li><strong>Vacation</strong></li>
<li><strong>Workshop</strong></li>
</ul>
<p>All categories are available in Hebrew and English.</p>
<h4>8. Tips</h4>
<ul>
<li><strong>Check your calendar regularly</strong> for new events and updates.</li>
<li><strong>Join early</strong>: Some events have limited spots.</li>
<li><strong>Contact your manager</strong> if you want a new event category or have questions about event approval.</li>
</ul>
<h3>Retiree Search &amp; Filter</h3>
<h4>Viewing Retiree Profiles</h4>
<ol>
<li>Go to <strong>"Retiree Search"</strong> from the main menu.</li>
<li>Browse the list of all retirees from your <strong>settlement</strong> (excluding yourself).</li>
<li>Click on a retiree to view their <strong>full profile</strong>.</li>
<li>The profile includes name, age, gender, previous job title, interests, and hobbies.</li>
<li>Click <strong>"Send Message"</strong> to contact the retiree directly.</li>
</ol>
<h4>Filtering Retirees</h4>
<ol>
<li>Use the <strong>filter options</strong> at the top of the screen:
<ul>
<li><strong>Interests</strong> (multi-select)</li>
<li><strong>Job Titles</strong> (multi-select)</li>
</ul>
</li>
<li>You can filter by one or more fields.</li>
<li>The list updates <strong>automatically in real-time</strong> based on your selections.</li>
</ol>
<h4>Filtering Logic</h4>
<ul>
<li>If you select <strong>interests or job titles</strong> as well, only retirees who match <strong>all selected filters</strong> will be shown.</li>
</ul>
<p><strong>Example</strong></p>
<p>If you choose:</p>
<ul>
<li>Interests: "Gardening", "Reading"</li>
<li>Job Title: "Teacher"</li>
</ul>
<p>Only retirees from your settlement who have at least one of the selected <strong>interests</strong>, <strong>and</strong> the job title "Teacher" will appear.</p>
<h3>Support</h3>
<p>If you need assistance, click on "Support" in the sidebar to contact your community administrator.</p>
<h3>Requesting Help</h3>
<h4>Submitting a Service Request</h4>
<ol>
<li>Click <strong>"Request Help"</strong> in your dashboard.</li>
<li>Select the type of service you need:
<ul>
<li><strong>Home Maintenance</strong>: Gardening, repairs, cleaning</li>
<li><strong>Transportation</strong>: Rides to appointments, shopping</li>
<li><strong>Technology Help</strong>: Computer assistance, phone setup</li>
<li><strong>Social Support</strong>: Companionship, conversation</li>
<li><strong>Other</strong>: Specify your need</li>
</ul>
</li>
<li>Fill in the details:
<ul>
<li><strong>Title</strong>: Brief description of what you need</li>
<li><strong>Description</strong>: Detailed explanation</li>
<li><strong>Preferred Date/Time</strong>: When you need the help</li>
<li><strong>Duration</strong>: How long the task will take</li>
<li><strong>Location</strong>: Where the help is needed</li>
</ul>
</li>
<li>Click <strong>"Submit Request"</strong>.</li>
</ol>
<h4>Tracking Your Requests</h4>
<ol>
<li>Go to <strong>"My Requests"</strong> in your dashboard.</li>
<li>View the status of your requests:
<ul>
<li><strong>Pending</strong>: Waiting for volunteer assignment</li>
<li><strong>Assigned</strong>: A volunteer has been assigned</li>
<li><strong>In Progress</strong>: Help is being provided</li>
<li><strong>Completed</strong>: Service has been finished</li>
</ul>
</li>
</ol>
<h3>Volunteering Your Time</h3>
<h4>Registering as a Volunteer</h4>
<ol>
<li>Click <strong>"Volunteer"</strong> in your dashboard.</li>
<li>Select the areas where you can help.</li>
<li>Add your availability schedule.</li>
<li>Click <strong>"Save Volunteer Profile"</strong>.</li>
</ol>
<h4>Responding to Service Requests</h4>
<ol>
<li>Go to <strong>"Available Requests"</strong> in the volunteer section.</li>
<li>Browse requests that match your skills.</li>
<li>Click on a request to see details.</li>
<li>Click <strong>"I Can Help"</strong> to volunteer.</li>
<li>Coordinate with the requester to arrange details.</li>
</ol>
<h3>Using the Chat System</h3>
<h4>Sending Messages or Starting a Phone Call</h4>
<ol>
<li>Click <strong>"Messages"</strong> in the sidebar.</li>
<li>Click <strong>"New Message"</strong>.</li>
<li>Select the recipient(s) (only members of your settlement).</li>
<li>Type your message.</li>
<li>Click <strong>"Send"</strong>.
<ul>
<li>Your message will be pending approval from the other user.</li>
</ul>
</li>
<li>To start a phone call, click the phone icon in the chat window.</li>
</ol>
<h4>Receiving Messages</h4>
<ul>
<li>New messages appear in your inbox.</li>
<li>You'll see a notification badge on the Messages icon.</li>
<li>Click on a message to approve/decline, read, and reply.</li>
</ul>
<h3>Using Accessibility Tools</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click the <strong>"Settings"</strong> icon (gear symbol).</li>
<li>Select <strong>"Accessibility"</strong>.</li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size</li>
<li><strong>Medium</strong>: 20% larger</li>
<li><strong>Large</strong>: 40% larger</li>
<li><strong>Extra Large</strong>: 60% larger</li>
</ul>
</li>
</ol>
<h4>Language Selection</h4>
<ol>
<li>Click the language selector in the top-right corner.</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong></li>
<li><strong>עברית (Hebrew)</strong></li>
</ul>
</li>
</ol>
<h3>Notifications</h3>
<p>The Golden Generation platform uses notifications to keep you informed about important updates and activities. Notification types vary slightly depending on your user role (Retiree, Admin, Super Admin).</p>
<h4>Types of Notifications</h4>
<ul>
<li><strong>Event Status Updates</strong>: Get notified when an event you created is approved, rejected, edited, or about to start. <em>(Who receives this: Retirees (event creators), Admins (when managing events))</em></li>
<li><strong>Volunteer Opportunities</strong>: Be notified when there are new requests that match your volunteer profile. <em>(Who receives this: Retirees)</em></li>
<li><strong>Messages</strong>: Get a notification for new messages or calls in the chat system. <em>(Who receives this: All users)</em></li>
<li><strong>System Announcements</strong>: Receive a welcome message when creating an account, and occasional system-wide announcements. <em>(Who receives this: All users)</em></li>
</ul>
<h4>How Notifications Work</h4>
<ul>
<li>Notifications appear as <strong>badges or alerts</strong> in the top bar or sidebar of your dashboard.</li>
<li>Clicking a notification takes you directly to the relevant page (event, request, message, etc.).</li>
<li>Some notifications may also be sent to your <strong>registered email address</strong>, depending on your account settings.</li>
</ul>
<h4>Managing Notification Preferences</h4>
<ol>
<li>Go to <strong>Settings &gt; Notifications</strong>.</li>
<li>Choose which types of notifications you want to receive:
<ul>
<li>In-app notifications</li>
<li>Email notifications</li>
</ul>
</li>
<li>Save your preferences.</li>
</ol>
<h4>Tips</h4>
<ul>
<li>Check your notifications regularly to stay updated on community activities.</li>
<li>If you are not receiving notifications:
<ul>
<li>Check your <strong>email spam folder</strong>.</li>
<li>Review your <strong>notification settings</strong>.</li>
</ul>
</li>
</ul>
<h3>Settings</h3>
<p>The <strong>Settings</strong> menu allows you to personalize your experience and manage your account:</p>
<ul>
<li><strong>Edit Profile</strong>: Update your personal information, contact details, and profile picture.</li>
<li><strong>Accessibility</strong>: Adjust font size, enable high-contrast mode.</li>
<li><strong>Account Security</strong>: Change your password.</li>
</ul>
<h3>Support</h3>
<p>Click on "Support" to access the help center or contact your admin.</p>
<h3>Logout</h3>
<p>Click <strong>"Logout"</strong> to sign out of your account.</p>
<h2>Admin Guide</h2>
<h3>Admin Dashboard Overview</h3>
<p>As an admin, you manage your settlement's community activities. Your dashboard includes:</p>
<ul>
<li><strong>Home Page</strong>: Contains shortcuts to all dashboard features and a recent activity feed for quick access.</li>
<li><strong>Upcoming Events</strong>: Create and manage events for your community.</li>
<li><strong>Calendar</strong>: View and manage event schedules</li>
<li><strong>Category Management</strong>: Organize and edit event categories.</li>
<li><strong>Retiree Management</strong>: View and manage all settlement members with advanced, dynamic filters based on all sign-up fields.</li>
<li><strong>Messages</strong>: Community communications and private messages</li>
<li><strong>Service Requests</strong>: Assign volunteers to requests and track progress.</li>
<li><strong>Volunteers</strong>: Manage and communicate with volunteers.</li>
<li><strong>Analytics</strong>: View settlement activity reports and key metrics.</li>
<li><strong>Settings</strong>: Manage your account</li>
</ul>
<h3>Creating Events</h3>
<h4>Basic Event Creation</h4>
<ol>
<li>Click <strong>"Create Event"</strong> in your dashboard.</li>
<li>Fill in the event details:
<ul>
<li><strong>Title</strong>: Clear, descriptive name (3–100 characters)</li>
<li><strong>Description</strong>: Detailed information about the event (up to 1000 characters)</li>
<li><strong>Category</strong>: Select an appropriate category or add a new one</li>
<li><strong>Starting and Ending Date</strong>: Choose the event date</li>
<li><strong>Starting and Ending Time</strong>: Set start and end times (minimum 30 minutes)</li>
<li><strong>Location</strong>: Venue or meeting point</li>
<li><strong>Maximum Participants</strong>: Set a limit if needed (1–1000 participants)</li>
<li><strong>Image</strong>: Upload a JPG, PNG, GIF, or WebP image (up to 5MB)</li>
</ul>
</li>
<li>Click <strong>"Create Event"</strong> to publish.</li>
</ol>
<h4>Advanced Event Settings</h4>
<ul>
<li><strong>Prerequisites</strong>: Add requirements for participation (e.g., age, skills)</li>
<li><strong>Attachments</strong>: Add relevant documents or images for participants</li>
</ul>
<h4>Event Categories</h4>
<ul>
<li><strong>House party</strong></li>
<li><strong>Lecture</strong></li>
<li><strong>Social event</strong></li>
<li><strong>Trip</strong></li>
<li><strong>Vacation</strong></li>
<li><strong>Workshop</strong></li>
</ul>
<h3>Managing Events</h3>
<h4>Editing Events</h4>
<ol>
<li>Go to <strong>"Upcoming Events."</strong></li>
<li>Find the event you want to edit.</li>
<li>Click <strong>"Edit."</strong></li>
<li>Make your changes.</li>
<li>Click <strong>"Save Changes."</strong></li>
</ol>
<h4>Deleting Events</h4>
<ol>
<li>Find the event in your list.</li>
<li>Click <strong>"Delete Event."</strong></li>
<li>Confirm the cancellation.</li>
</ol>
<h4>Event Approval (for Retiree-Created Events)</h4>
<ol>
<li>Go to <strong>"Pending Approvals."</strong></li>
<li>Review the event details.</li>
<li>Check if it meets community guidelines.</li>
<li>Click <strong>"Approve"</strong> or <strong>"Reject."</strong></li>
</ol>
<h3>Managing Users</h3>
<h4>Viewing User Profiles</h4>
<ol>
<li>Go to <strong>"Retiree Management."</strong></li>
<li>Browse all settlement members.</li>
<li>Click on a user to view their profile.</li>
<li>Use filters to search by any sign-up field (e.g., age, interests, skills).</li>
<li>Click <strong>"Save Filter"</strong> to reuse it later (see <strong>"Load Filters"</strong> list).</li>
</ol>
<h4>User Communication</h4>
<ul>
<li><strong>Send announcements</strong> to all settlement members.</li>
<li><strong>Contact specific users</strong> for support or information.</li>
<li><strong>Coordinate</strong> with volunteers and service requesters.</li>
</ul>
<h3>Managing Service Requests</h3>
<h4>Reviewing Requests</h4>
<ol>
<li>Go to <strong>"Service Requests."</strong></li>
<li>View all pending requests in your settlement.</li>
<li>Check request details and requirements.</li>
<li>Assess urgency and complexity.</li>
</ol>
<h4>Assigning Volunteers</h4>
<ol>
<li>Click on a service request.</li>
<li>View available volunteers with matching skills.</li>
<li>Check volunteer availability.</li>
<li>Click <strong>"Assign Volunteer."</strong></li>
<li>Both the requester and volunteer are notified of the assignment.</li>
</ol>
<h4>Tracking Progress</h4>
<ol>
<li>Monitor request status updates.</li>
<li>Follow up on completed services.</li>
<li>Address any issues or conflicts as needed.</li>
</ol>
<h4>Smart Matching Algorithm for Service Requests</h4>
<p>This algorithm connects volunteer requests to registered users, by comparing common fields such as location, skills, availability, and interests.</p>
<ol>
<li><strong>Field mapping</strong>: The administrator defines which fields in the service requests correspond to the fields in the user profile (for example, Location ↔ Location, Skills ↔ Skills).</li>
<li><strong>Dynamic weights</strong>: Each field has a defined weight (level of importance) that can be changed at any time by the manager.</li>
<li><strong>Calculating a conformity score</strong>:
<ul>
<li>A comparison is made between the values of the fields (precise, partial or overlapping match).</li>
<li>The result is multiplied by the weight of that field.</li>
<li>All weighted scores are added up to an overall matching score.</li>
</ul>
</li>
<li><strong>Top matches</strong>: Users are sorted by score, and the highest match profiles are displayed for each request.</li>
</ol>
<p><strong>🛠️ Management options for the administrator:</strong></p>
<ol>
<li>Set up and update the field mapping.</li>
<li>Change the weights of each field at any time.</li>
<li>Rematch all current requests with the click of a button.</li>
<li>Export the results of the matches.</li>
<li>Send a personalized invitation to each user that matches a specific request.</li>
</ol>
<h3>Analytics and Reporting</h3>
<h4>Settlement Analytics</h4>
<ol>
<li>Go to <strong>"Analytics"</strong> in your dashboard.</li>
<li>View key metrics:
<ul>
<li><strong>Active Users</strong>: Number of engaged members</li>
<li><strong>Event Participation</strong>: Attendance rates</li>
<li><strong>Service Requests</strong>: Types and completion rates</li>
<li><strong>Time Credits</strong>: Total earned and spent</li>
</ul>
</li>
</ol>
<h3>Filtering and Searching</h3>
<h4>Event Search</h4>
<ol>
<li>Use the search bar to find specific events.</li>
<li>Apply filters:
<ul>
<li><strong>Date Range</strong>: Past or future events</li>
<li><strong>Category</strong>: Filter by event type</li>
<li><strong>Location</strong>: Specific venues</li>
<li><strong>Created by Me</strong>: Events you created</li>
</ul>
</li>
</ol>
<h4>User Search</h4>
<ol>
<li>Search for users by name or username.</li>
<li>Filter by activity level or volunteer status.</li>
<li>Find users with specific skills or interests.</li>
</ol>
<h3>Volunteering Your Time</h3>
<h4>Registering as a Volunteer</h4>
<ol>
<li>Click <strong>"Volunteer"</strong> in your dashboard.</li>
<li>Select the areas where you can help:
<ul>
<li><strong>Home Maintenance</strong>: Gardening, repairs, cleaning</li>
<li><strong>Transportation</strong>: Providing rides</li>
<li><strong>Technology Support</strong>: Computer help, phone assistance</li>
<li><strong>Social Support</strong>: Companionship, conversation</li>
<li><strong>Teaching</strong>: Sharing skills and knowledge</li>
</ul>
</li>
<li>Add your availability schedule.</li>
<li>Click <strong>"Save Volunteer Profile."</strong></li>
</ol>
<h4>Responding to Service Requests</h4>
<ol>
<li>Go to <strong>"Available Requests"</strong> in the volunteer section.</li>
<li>Browse requests that match your skills.</li>
<li>Click on a request to see details.</li>
<li>Click <strong>"Add request"</strong> to volunteer.</li>
<li>Coordinate with the requester to arrange details.</li>
</ol>
<h3>Using the Chat System</h3>
<h4>Sending Messages</h4>
<ol>
<li>Click <strong>"Messages"</strong> in the sidebar.</li>
<li>Click <strong>"New Message" or start a phone call</strong></li>
<li>Select the recipient(s).</li>
<li>Type your message.</li>
<li>Click <strong>"Send."</strong></li>
</ol>
<h4>Receiving Messages</h4>
<ul>
<li>New messages appear in your inbox.</li>
<li>You'll see a notification badge on the Messages icon.</li>
<li>Click on a message to read and reply.</li>
</ul>
<h3>Using Accessibility Tools</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click the <strong>"Settings"</strong> icon (gear symbol).</li>
<li>Select <strong>"Accessibility."</strong></li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size</li>
<li><strong>Medium</strong>: 20% larger</li>
<li><strong>Large</strong>: 40% larger</li>
<li><strong>Extra Large</strong>: 60% larger</li>
</ul>
</li>
</ol>
<h4>Language Selection</h4>
<ol>
<li>Click the language selector in the top-right corner.</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong></li>
<li><strong>עברית (Hebrew)</strong></li>
</ul>
</li>
</ol>
<h2>Super Admin Guide</h2>
<h3>Super Admin Dashboard Overview</h3>
<p>As a Super Admin, you manage the entire platform across all settlements and communities. Your dashboard includes everything available to admins, plus:</p>
<ul>
<li><strong>Settlement (Community) Management</strong>: Add, edit, activate/deactivate, and upload settlements/communities.</li>
<li><strong>Admin (Manager) Management</strong>: Assign, create, edit, and remove community managers.</li>
<li><strong>Category Management</strong>: Add, edit, and delete event/service categories with color coding and multilingual support.</li>
<li><strong>System-Wide Settings</strong>: Configure platform-wide options and security.</li>
<li><strong>Global Analytics</strong>: View statistics and reports for all users, managers, and communities.</li>
</ul>
<h3>1. Managing Settlements (Communities)</h3>
<h4>1.1. Adding or Editing a Settlement</h4>
<ol>
<li>Go to <strong>"Settlement Management"</strong>.</li>
<li>To add or edit a settlement:
<ul>
<li><strong>Search</strong> for an existing settlement by name.</li>
<li>Click <strong>"Add/Edit"</strong> to add or edit a settlement manually.</li>
<li>Or click <strong>"Upload"</strong> to upload a new settlements CSV file (e.g., <code>settlements_list.csv</code>) for bulk updates.
<ul>
<li>Press <strong>"Replace all"</strong> to override the entire list with the uploaded file.</li>
</ul>
</li>
<li>Assign a new Admin:
<ul>
<li>Enter the manager's email, username, and phone number.</li>
<li>The system will:
<ul>
<li>Create the user in Firebase Auth with a temporary password.</li>
<li>Send a password reset email.</li>
<li>Create the manager's profile in Firestore.</li>
<li>Assign the "Admin" role and link to the community.</li>
</ul>
</li>
<li>Click <strong>"Assign"</strong>.</li>
</ul>
</li>
</ul>
</li>
</ol>
<h4>1.2. Uploading Communities from a CSV File</h4>
<ul>
<li>Use a structured CSV file with all community details.</li>
<li>The system will automatically process and add communities to the database.</li>
<li>Only successfully uploaded communities will be available for manager assignment.</li>
</ul>
<h4>1.3. Managing Community Availability</h4>
<ul>
<li><strong>Activate/Deactivate</strong>: Toggle a community's availability (green = available, red = unavailable).</li>
<li><strong>Filter</strong>: View only available or unavailable communities.</li>
<li><strong>Delete</strong>: Remove a community from the available list (data is retained in the database; full deletion is not currently available).</li>
</ul>
<h4>1.4. Search and Filter</h4>
<ul>
<li>Search communities by name.</li>
<li>Filter by status (available/unavailable).</li>
<li>View detailed information for each community.</li>
</ul>
<h3>2. Managing Managers (Admins)</h3>
<h4>Managing Existing Managers</h4>
<ul>
<li>Go to <strong>"Admin Management"</strong> or the "Admins" section in <strong>"Settlement Management"</strong>.</li>
<li><strong>View</strong>: See a full list of managers with details (name, email, phone, assigned community).</li>
<li><strong>Edit</strong>: Update manager details.</li>
<li><strong>Delete</strong>: Remove a manager's assignment (requires confirmation; does not fully delete the manager).</li>
<li>See assignment status and the number of seniors in each community.</li>
</ul>
<h3>3. Advanced Visual Display</h3>
<ul>
<li><strong>Community Cards</strong>: Each community is shown as a card with status color (green/red) and number of seniors.</li>
<li><strong>Visual Indicators</strong>: Colored tags, icons for actions, and quick edit/delete buttons.</li>
<li><strong>Detailed Models</strong>: View and edit manager/community details and statistics.</li>
</ul>
<h3>4. Statistics and Reports</h3>
<ul>
<li><strong>User Count</strong>: See the number of seniors, active managers, and available communities.</li>
<li><strong>Real-Time Reports</strong>: Automatic updates, action history, and immediate display of changes.</li>
<li><strong>Global Analytics</strong>: View platform-wide statistics, including:
<ul>
<li>Total registered users</li>
<li>Active settlements</li>
<li>System-wide event participation</li>
</ul>
</li>
</ul>
<h3>5. Security and Privacy</h3>
<ul>
<li><strong>Access Permissions</strong>: Only Super Admins can access these features. Identity verification is required for sensitive actions.</li>
<li><strong>Activity Log</strong>: All actions are logged for security.</li>
<li><strong>Data Protection</strong>: Confirmation required for sensitive actions, automatic backups, and change history retention.</li>
</ul>
<h3>6. Category Management</h3>
<ul>
<li><strong>Add Category</strong>: Go to the category management screen, click "Add Category," enter the name and translations, and select a color.</li>
<li><strong>Edit Category</strong>: Click "Edit" next to a category, change the name or color, and click "Save."</li>
<li><strong>Delete Category</strong>: Click "Delete" and confirm (ensure no items are associated before deleting).</li>
<li><strong>Color Coding</strong>: Each category has a color for easy identification.</li>
<li><strong>Multilingual</strong>: Categories support Hebrew (required) and English (required).</li>
</ul>
<h3>7. Additional Features and Limitations</h3>
<ul>
<li><strong>File Management</strong>: Use structured CSV files for bulk community management.</li>
<li><strong>Responsive Design</strong>: Works on all devices, with easy navigation and clear feedback.</li>
<li><strong>Performance</strong>: Fast loading, real-time updates, and system optimization.</li>
</ul>
<h2>Accessibility Features</h2>
<h3>Visual Accessibility</h3>
<h4>Font Size Adjustment</h4>
<ol>
<li>Click <strong>"Settings"</strong> → <strong>"Accessibility"</strong></li>
<li>Choose your preferred font size:
<ul>
<li><strong>Small</strong>: Default size (16px)</li>
<li><strong>Medium</strong>: 20% larger (19px)</li>
<li><strong>Large</strong>: 40% larger (22px)</li>
<li><strong>Extra Large</strong>: 60% larger (26px)</li>
</ul>
</li>
</ol>
<h3>Language Support</h3>
<h4>Changing Language</h4>
<ol>
<li>Click the language selector in the top-right corner</li>
<li>Choose your preferred language:
<ul>
<li><strong>English</strong>: Default language</li>
<li><strong>עברית</strong>: Hebrew with right-to-left support</li>
</ul>
</li>
</ol>
<h4>Right-to-Left (RTL) Support</h4>
<ul>
<li><strong>Automatic Detection</strong>: Interface adjusts automatically</li>
<li><strong>Text Direction</strong>: Text flows correctly for Hebrew</li>
<li><strong>Layout Adjustment</strong>: Buttons and menus align properly</li>
<li><strong>Number Formatting</strong>: Dates and times display correctly</li>
</ul>
<h3>Mobile Accessibility</h3>
<h4>Responsive Design</h4>
<ul>
<li><strong>Mobile-Friendly</strong>: Works on all device sizes</li>
<li><strong>Touch-Friendly</strong>: Large buttons and touch targets</li>
<li><strong>Zoom Support</strong>: Pinch to zoom without breaking layout</li>
<li><strong>Orientation Support</strong>: Works in portrait and landscape</li>
</ul>
<h4>Contact Information</h4>
<ul>
<li><strong>Your Settlement Admin</strong>: First point of contact for most issues</li>
<li><strong>Platform Support</strong>: Available through the help section</li>
<li><strong>Emergency Contact</strong>: For urgent matters, contact your admin directly</li>
</ul>
<h4>Support Hours</h4>
<ul>
<li><strong>Admin Support</strong>: Available during business hours</li>
<li><strong>Platform Support</strong>: 24/7 automated help system</li>
<li><strong>Emergency Support</strong>: Available for urgent community matters</li>
</ul>
<h4>Before Contacting Support</h4>
<ol>
<li>Restart your browser</li>
<li>Clear your browser cache</li>
<li>Try a different device if possible</li>
</ol>
<h2>Glossary</h2>
<h3>Platform Terms</h3>
<ul>
<li><strong>Admin</strong>: Community administrator who manages events and users in a settlement</li>
<li><strong>Dashboard</strong>: Your personal homepage showing your activities and options</li>
<li><strong>Event</strong>: A community activity or gathering organized through the platform</li>
<li><strong>Settlement</strong>: A geographic community or area served by the platform</li>
<li><strong>Super Admin</strong>: System administrator who manages the entire platform</li>
</ul>
<h3>User Roles</h3>
<ul>
<li><strong>Retiree</strong>: Community member who participates in events and exchanges services</li>
<li><strong>Admin</strong>: Settlement manager who coordinates activities and assists users</li>
<li><strong>Super Admin</strong>: Platform administrator who manages the entire system</li>
</ul>
<h3>Event Terms</h3>
<ul>
<li><strong>Category</strong>: Type of event (Social, Educational, Health, etc.)</li>
<li><strong>Participant</strong>: Someone who has registered to attend an event</li>
<li><strong>Registration</strong>: Process of signing up to attend an event</li>
</ul>
<h3>Service Terms</h3>
<ul>
<li><strong>Service Request</strong>: A request for help from another community member</li>
<li><strong>Volunteer</strong>: Someone who offers to provide help or services</li>
<li><strong>Assignment</strong>: Process of matching a volunteer with a service request</li>
<li><strong>Completion</strong>: When a service has been successfully provided</li>
</ul>
<h3>Technical Terms</h3>
<ul>
<li><strong>Browser</strong>: Software used to access the internet (Chrome, Firefox, Safari, etc.)</li>
<li><strong>Cache</strong>: Temporary storage that helps pages load faster</li>
<li><strong>Login</strong>: Process of entering your account credentials</li>
<li><strong>Password</strong>: Secret code that protects your account</li>
<li><strong>Username</strong>: Your unique identifier on the platform</li>
</ul>
<h3>Accessibility Terms</h3>
<ul>
<li><strong>High Contrast</strong>: Display mode that makes text easier to read</li>
<li><strong>RTL</strong>: Right-to-left text direction for Hebrew</li>
</ul>
<h3>Time Banking Terms</h3>
<p><em>Note: Time Banking terms section appears to be incomplete in the original document</em></p>
<h2>Conclusion</h2>
<p>Golden Generation is designed to strengthen community bonds and support retirees through mutual assistance and social engagement. By participating in the time banking system, you can:</p>
<ul>
<li><strong>Build Connections</strong>: Meet and interact with other community members</li>
<li><strong>Share Skills</strong>: Offer your expertise and learn from others</li>
<li><strong>Stay Active</strong>: Participate in events and activities</li>
<li><strong>Get Help</strong>: Receive assistance when you need it</li>
<li><strong>Give Back</strong>: Contribute to your community's well-being</li>
</ul>
<h3>Getting the Most from the Platform</h3>
<ol>
<li><strong>Start Small</strong>: Begin with simple activities and build up</li>
<li><strong>Be Active</strong>: Regular participation helps you build relationships</li>
<li><strong>Be Patient</strong>: Building trust takes time</li>
<li><strong>Ask for Help</strong>: Don't hesitate to contact your admin or other users</li>
<li><strong>Stay Connected</strong>: Check the platform regularly for new opportunities</li>
</ol>
<h3>Community Guidelines</h3>
<ul>
<li><strong>Be Respectful</strong>: Treat all members with kindness and respect</li>
<li><strong>Be Reliable</strong>: Show up when you commit to help</li>
<li><strong>Be Honest</strong>: Report accurate time spent and received</li>
<li><strong>Be Inclusive</strong>: Welcome new members and help them get started</li>
<li><strong>Be Safe</strong>: Follow safety guidelines an</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Golden Generation - User Manual

## Time Banking Platform for Community Engagement

## Table of Contents

1. [[Introduction](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#introduction)](#introduction)
2. [[System Requirements](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#system-requirements)](#system-requirements)
3. [[Installation Instructions](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#installation-instructions)](#installation-instructions)
4. [[User Roles & Permissions](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#user-roles--permissions)](#user-roles--permissions)
5. [[Getting Started](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#getting-started)](#getting-started)
6. [[Retiree Guide](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#retiree-guide)](#retiree-guide)
7. [[Admin Guide](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#admin-guide)](#admin-guide)
8. [[Super Admin Guide](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#super-admin-guide)](#super-admin-guide)
9. [[Accessibility Features](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#accessibility-features)](#accessibility-features)
10. [[Glossary](https://claude.ai/chat/e03cb7d3-1f0b-418a-aa25-92ec811dc18a#glossary)](#glossary)

## Introduction

### What is Golden Generation?

Golden Generation is a web-based time banking platform designed to strengthen community bonds and support retirees through mutual assistance and social engagement. The platform enables community members to exchange services, participate in events, and build meaningful connections.

### The Problem We Solve

Many retirees face challenges with:

- **Social Isolation**: Limited opportunities to connect with others
- **Service Access**: Difficulty finding help for daily tasks
- **Community Engagement**: Lack of structured activities and events
- **Skill Sharing**: No platform to share valuable life experiences

### The Target Audience

**Retirees aged 50 and above** who are looking to stay active, socially engaged, and contribute to their communities through volunteering, events, and shared interests.

Additionally, the platform is also designed for **community administrators and organization staff** who manage retirees, coordinate activities, and oversee settlement-based operations.

## System Requirements

**Software Requirements:**

- **Supported Languages:** Hebrew, English
- **Technologies:**
  - React (Frontend)
  - Node.js (Backend)
  - Firebase (Authentication, Database, Storage)
  - Vite (Development and Build Tool)
  - JavaScript, TypeScript
  - HTML, CSS

## Installation Instructions

### Installing Golden Generation to Your Phone (PWA)

Golden Generation is a Progressive Web App (PWA), which means you can install it to your home screen and use it like a native app — without needing to visit the browser every time.

#### 📱 iOS (iPhone & iPad)

1. Open **golden-generation.vercel.app** in **Safari**.
2. Tap the **Share** icon at the bottom of the screen.
3. Scroll down and tap **"Add to Home Screen."**
4. Tap **Add** in the top-right corner.

The app will now appear on your home screen like any other app.

#### 🤖 Android

1. Open **golden-generation.vercel.app** in **Chrome**.
2. You should see a pop-up at the bottom saying **"Add Golden Generation to Home Screen."**
   - If not, tap the **three-dot menu** (⋮) in the top right corner.
3. Select **"Install App"** or **"Add to Home Screen."**
4. Confirm when prompted.

The app will now be available from your home screen.

💡 **Tip:** Make sure your internet connection is active when installing the app for the first time.

**Link to the web application**: https://golden-generation.vercel.app/login

## User Roles & Permissions

| Feature | Retiree | Admin | Super Admin |
|---------|---------|-------|-------------|
| **Profile Management** | ✅ View & Edit Own | ✅ View All in Settlement | ✅ View All System-wide |
| **Event Participation** | ✅ Join Events | ✅ Create/Edit Events | ✅ Create/Edit All Events |
| **Event Creation** | ❌ | ✅ Settlement Events | ✅ All Events |
| **Volunteer Registration** | ✅ Register as Volunteer | ✅ Assign Volunteers | ✅ Assign All Volunteers |
| **Service Requests** | ✅ Submit Requests | ✅ Manage Settlement Requests | ✅ Manage All Requests |
| **User Management** | ❌ | ✅ View Settlement Users | ✅ Manage All Users |
| **Settlement Management** | ❌ | ❌ | ✅ Add/Remove Settlements |
| **Analytics** | ❌ | ✅ Settlement Analytics | ✅ System-wide Analytics |
| **System Settings** | ❌ | ❌ | ✅ Configure Platform |

## Getting Started

### Creating Your Account

#### Step 1: Access the Platform

1. Open your web browser (Chrome, Firefox, Safari, or Edge)
2. Navigate to the Golden Generation website
3. Click the **"Sign Up"** button

> **🔶 Important:** Registration is open to users aged **50 and above** only.

#### Step 2: Choose Your Settlement

1. Select your settlement from the dropdown menu
2. If your settlement is not listed, contact your community administrator
3. Click **"Continue"**

#### Step 3: Create Your Credentials

1. Enter your email address
2. Choose a username (this will be visible to other community members)
3. Create a strong password (minimum 8 characters with uppercase, lowercase, and number)
4. Click **"Continue"**

#### Step 4: Personal Information

1. Fill in your contact information (phone number, address)
2. Select your marital status
3. Choose your native language and Hebrew proficiency level
4. Indicate if you're a new immigrant and provide arrival details
5. Click **"Continue"**

#### Step 5: Work Background

1. Select your professional background from the categories
2. Choose your retirement status
3. Add any academic degrees or certifications
4. Click **"Continue"**

#### Step 6: Lifestyle & Interests

1. Select your hobbies and interests
2. Indicate if you have a car or carry a weapon
3. Add any health conditions (optional)
4. Click **"Continue"**

#### Step 7: Veterans Community

1. Indicate your military service history
2. Add any relevant community service experience
3. Click **"Complete Registration"**

### Logging In

1. Go to the Golden Generation website
2. Enter your email address and password
3. Click **"Sign In"**
4. You'll be redirected to your personalized dashboard

## Retiree Guide

### Dashboard Overview

Your dashboard is your central hub for all community activities. It includes:

- **Upcoming Events**: Events you can join
- **Retiree Search & Filter**: Search for another retiree in your settlement by interests and jobs
- **Service Requests**: Help you need or can provide
- **Volunteers**: Opportunities to help others
- **Calendar**: View all your joined/created events
- **Messages**: Community communications and private messages
- **Settings**: Manage your account
- **Support**: Asking for help from your admin

### Managing Your Profile

#### Editing Your Profile

1. Click on the **"Settings"** icon (usually a gear symbol).
2. Select **"Edit Profile"** from the menu.
3. Update any information you'd like to change, such as your name, contact details, or interests.
4. Click **"Save Changes"** to update your profile.

#### Adding or Changing Your Profile Picture

1. In your profile settings, click **"Change Photo"**.
2. Select an image from your device (JPG, PNG, GIF, or WebP format, up to 5MB).
3. Crop the image if needed.
4. Click **"Save"**.

### Event Management and Calendar (for Retirees)

The Event Management and Calendar module lets you:

- View upcoming events in your community
- Create new events (with manager approval)
- Join or leave events
- See your personal schedule in a color-coded calendar

#### 1. Viewing Events

- Go to **"Upcoming Events"** or open your **Calendar** from the icon.
- Events are color-coded by category (e.g., Sports, Health, Education).
- Use filters to find events by category, date, or location.
- Click on any event to see full details: title, image, description, location, date, time, and participant list (if you are the creator).

#### 2. Creating a New Event

As a retiree, you can suggest new events for your community. These will be reviewed by a manager before being published.

**Step-by-Step: Creating an Event**

1. Click **"Create Event"** in your dashboard or click a date in the calendar and select "Create Event."
2. Fill in the event details:
   - **Title**: Enter a clear event name (3–100 characters).
   - **Category**: Choose from the list (e.g., Sports, Health, Education). If you don't see a suitable category, ask your manager to add one.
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
4. Click **"Create Event"**.

> **Note:** Events you create will be set to **Pending Approval**. A manager will review and approve or reject your event. You'll receive a notification when a decision is made.

#### 3. Managing Your Events

- **Edit or Delete**: You can edit or delete only the events you created, as long as they are not yet approved or have not started.
- **View Participants**: If you created the event, you can see who has joined.
- **Join/Leave**: For any event, you can click **"Join"** to participate or **"Leave"** to cancel your registration (You will see a "**joined**" badge on the event card that you have joined).

#### 4. Calendar Features

- **Views**: Switch between Month, Week, or Day views.
- **Navigation**: Use arrows or the date picker to move between dates.
- **Color Coding**: Each event category has its own color for easy identification.
- **Quick Create**: Click any date in the calendar to open the event creation form.

#### 5. Event Approval System

- Events created by retirees are **pending** until approved by a manager.
- Managers see a list of pending events and can approve or reject them.
- You will be notified automatically when your event is approved or rejected.

#### 6. Permissions and Roles

| User Role | What You Can Do |
|-----------|----------------|
| **Retiree (You)** | Create events (pending approval), edit/delete your own events, join/leave events |
| **Manager/Admin** | Approve/reject events, edit/delete any event, view all participants, manage categories |
| **System Admin** | All manager permissions, plus manage associations and advanced settings |

- **Editing/Deleting**: You can only edit or delete events you created.
- **Joining/Leaving**: You can join or leave any event that is open for registration (You will see a "**joined**" badge on the event card that you have joined).
- **Category Management**: Only managers can create new categories or assign custom colors.

#### 7. Example Event Categories

- **House party**
- **Lecture**
- **Social event**
- **Trip**
- **Vacation**
- **Workshop**

All categories are available in Hebrew and English.

#### 8. Tips

- **Check your calendar regularly** for new events and updates.
- **Join early**: Some events have limited spots.
- **Contact your manager** if you want a new event category or have questions about event approval.

### Retiree Search & Filter

#### Viewing Retiree Profiles

1. Go to **"Retiree Search"** from the main menu.
2. Browse the list of all retirees from your **settlement** (excluding yourself).
3. Click on a retiree to view their **full profile**.
4. The profile includes name, age, gender, previous job title, interests, and hobbies.
5. Click **"Send Message"** to contact the retiree directly.

#### Filtering Retirees

1. Use the **filter options** at the top of the screen:
   - **Interests** (multi-select)
   - **Job Titles** (multi-select)
2. You can filter by one or more fields.
3. The list updates **automatically in real-time** based on your selections.

#### Filtering Logic

- If you select **interests or job titles** as well, only retirees who match **all selected filters** will be shown.

**Example**

If you choose:
- Interests: "Gardening", "Reading"
- Job Title: "Teacher"

Only retirees from your settlement who have at least one of the selected **interests**, **and** the job title "Teacher" will appear.

### Support

If you need assistance, click on "Support" in the sidebar to contact your community administrator.

### Requesting Help

#### Submitting a Service Request

1. Click **"Request Help"** in your dashboard.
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
4. Click **"Submit Request"**.

#### Tracking Your Requests

1. Go to **"My Requests"** in your dashboard.
2. View the status of your requests:
   - **Pending**: Waiting for volunteer assignment
   - **Assigned**: A volunteer has been assigned
   - **In Progress**: Help is being provided
   - **Completed**: Service has been finished

### Volunteering Your Time

#### Registering as a Volunteer

1. Click **"Volunteer"** in your dashboard.
2. Select the areas where you can help.
3. Add your availability schedule.
4. Click **"Save Volunteer Profile"**.

#### Responding to Service Requests

1. Go to **"Available Requests"** in the volunteer section.
2. Browse requests that match your skills.
3. Click on a request to see details.
4. Click **"I Can Help"** to volunteer.
5. Coordinate with the requester to arrange details.

### Using the Chat System

#### Sending Messages or Starting a Phone Call

1. Click **"Messages"** in the sidebar.
2. Click **"New Message"**.
3. Select the recipient(s) (only members of your settlement).
4. Type your message.
5. Click **"Send"**.
   - Your message will be pending approval from the other user.
6. To start a phone call, click the phone icon in the chat window.

#### Receiving Messages

- New messages appear in your inbox.
- You'll see a notification badge on the Messages icon.
- Click on a message to approve/decline, read, and reply.

### Using Accessibility Tools

#### Font Size Adjustment

1. Click the **"Settings"** icon (gear symbol).
2. Select **"Accessibility"**.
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

### Notifications

The Golden Generation platform uses notifications to keep you informed about important updates and activities. Notification types vary slightly depending on your user role (Retiree, Admin, Super Admin).

#### Types of Notifications

- **Event Status Updates**: Get notified when an event you created is approved, rejected, edited, or about to start. *(Who receives this: Retirees (event creators), Admins (when managing events))*
- **Volunteer Opportunities**: Be notified when there are new requests that match your volunteer profile. *(Who receives this: Retirees)*
- **Messages**: Get a notification for new messages or calls in the chat system. *(Who receives this: All users)*
- **System Announcements**: Receive a welcome message when creating an account, and occasional system-wide announcements. *(Who receives this: All users)*

#### How Notifications Work

- Notifications appear as **badges or alerts** in the top bar or sidebar of your dashboard.
- Clicking a notification takes you directly to the relevant page (event, request, message, etc.).
- Some notifications may also be sent to your **registered email address**, depending on your account settings.

#### Managing Notification Preferences

1. Go to **Settings > Notifications**.
2. Choose which types of notifications you want to receive:
   - In-app notifications
   - Email notifications
3. Save your preferences.

#### Tips

- Check your notifications regularly to stay updated on community activities.
- If you are not receiving notifications:
  - Check your **email spam folder**.
  - Review your **notification settings**.

### Settings

The **Settings** menu allows you to personalize your experience and manage your account:

- **Edit Profile**: Update your personal information, contact details, and profile picture.
- **Accessibility**: Adjust font size, enable high-contrast mode.
- **Account Security**: Change your password.

### Support

Click on "Support" to access the help center or contact your admin.

### Logout

Click **"Logout"** to sign out of your account.

## Admin Guide

### Admin Dashboard Overview

As an admin, you manage your settlement's community activities. Your dashboard includes:

- **Home Page**: Contains shortcuts to all dashboard features and a recent activity feed for quick access.
- **Upcoming Events**: Create and manage events for your community.
- **Calendar**: View and manage event schedules
- **Category Management**: Organize and edit event categories.
- **Retiree Management**: View and manage all settlement members with advanced, dynamic filters based on all sign-up fields.
- **Messages**: Community communications and private messages
- **Service Requests**: Assign volunteers to requests and track progress.
- **Volunteers**: Manage and communicate with volunteers.
- **Analytics**: View settlement activity reports and key metrics.
- **Settings**: Manage your account

### Creating Events

#### Basic Event Creation

1. Click **"Create Event"** in your dashboard.
2. Fill in the event details:
   - **Title**: Clear, descriptive name (3–100 characters)
   - **Description**: Detailed information about the event (up to 1000 characters)
   - **Category**: Select an appropriate category or add a new one
   - **Starting and Ending Date**: Choose the event date
   - **Starting and Ending Time**: Set start and end times (minimum 30 minutes)
   - **Location**: Venue or meeting point
   - **Maximum Participants**: Set a limit if needed (1–1000 participants)
   - **Image**: Upload a JPG, PNG, GIF, or WebP image (up to 5MB)
3. Click **"Create Event"** to publish.

#### Advanced Event Settings

- **Prerequisites**: Add requirements for participation (e.g., age, skills)
- **Attachments**: Add relevant documents or images for participants

#### Event Categories

- **House party**
- **Lecture**
- **Social event**
- **Trip**
- **Vacation**
- **Workshop**

### Managing Events

#### Editing Events

1. Go to **"Upcoming Events."**
2. Find the event you want to edit.
3. Click **"Edit."**
4. Make your changes.
5. Click **"Save Changes."**

#### Deleting Events

1. Find the event in your list.
2. Click **"Delete Event."**
3. Confirm the cancellation.

#### Event Approval (for Retiree-Created Events)

1. Go to **"Pending Approvals."**
2. Review the event details.
3. Check if it meets community guidelines.
4. Click **"Approve"** or **"Reject."**

### Managing Users

#### Viewing User Profiles

1. Go to **"Retiree Management."**
2. Browse all settlement members.
3. Click on a user to view their profile.
4. Use filters to search by any sign-up field (e.g., age, interests, skills).
5. Click **"Save Filter"** to reuse it later (see **"Load Filters"** list).

#### User Communication

- **Send announcements** to all settlement members.
- **Contact specific users** for support or information.
- **Coordinate** with volunteers and service requesters.

### Managing Service Requests

#### Reviewing Requests

1. Go to **"Service Requests."**
2. View all pending requests in your settlement.
3. Check request details and requirements.
4. Assess urgency and complexity.

#### Assigning Volunteers

1. Click on a service request.
2. View available volunteers with matching skills.
3. Check volunteer availability.
4. Click **"Assign Volunteer."**
5. Both the requester and volunteer are notified of the assignment.

#### Tracking Progress

1. Monitor request status updates.
2. Follow up on completed services.
3. Address any issues or conflicts as needed.

#### Smart Matching Algorithm for Service Requests

This algorithm connects volunteer requests to registered users, by comparing common fields such as location, skills, availability, and interests.

1. **Field mapping**: The administrator defines which fields in the service requests correspond to the fields in the user profile (for example, Location ↔ Location, Skills ↔ Skills).
2. **Dynamic weights**: Each field has a defined weight (level of importance) that can be changed at any time by the manager.
3. **Calculating a conformity score**:
   - A comparison is made between the values of the fields (precise, partial or overlapping match).
   - The result is multiplied by the weight of that field.
   - All weighted scores are added up to an overall matching score.
4. **Top matches**: Users are sorted by score, and the highest match profiles are displayed for each request.

**🛠️ Management options for the administrator:**

1. Set up and update the field mapping.
2. Change the weights of each field at any time.
3. Rematch all current requests with the click of a button.
4. Export the results of the matches.
5. Send a personalized invitation to each user that matches a specific request.

### Analytics and Reporting

#### Settlement Analytics

1. Go to **"Analytics"** in your dashboard.
2. View key metrics:
   - **Active Users**: Number of engaged members
   - **Event Participation**: Attendance rates
   - **Service Requests**: Types and completion rates
   - **Time Credits**: Total earned and spent

### Filtering and Searching

#### Event Search

1. Use the search bar to find specific events.
2. Apply filters:
   - **Date Range**: Past or future events
   - **Category**: Filter by event type
   - **Location**: Specific venues
   - **Created by Me**: Events you created

#### User Search

1. Search for users by name or username.
2. Filter by activity level or volunteer status.
3. Find users with specific skills or interests.

### Volunteering Your Time

#### Registering as a Volunteer

1. Click **"Volunteer"** in your dashboard.
2. Select the areas where you can help:
   - **Home Maintenance**: Gardening, repairs, cleaning
   - **Transportation**: Providing rides
   - **Technology Support**: Computer help, phone assistance
   - **Social Support**: Companionship, conversation
   - **Teaching**: Sharing skills and knowledge
3. Add your availability schedule.
4. Click **"Save Volunteer Profile."**

#### Responding to Service Requests

1. Go to **"Available Requests"** in the volunteer section.
2. Browse requests that match your skills.
3. Click on a request to see details.
4. Click **"Add request"** to volunteer.
5. Coordinate with the requester to arrange details.

### Using the Chat System

#### Sending Messages

1. Click **"Messages"** in the sidebar.
2. Click **"New Message" or start a phone call**
3. Select the recipient(s).
4. Type your message.
5. Click **"Send."**

#### Receiving Messages

- New messages appear in your inbox.
- You'll see a notification badge on the Messages icon.
- Click on a message to read and reply.

### Using Accessibility Tools

#### Font Size Adjustment

1. Click the **"Settings"** icon (gear symbol).
2. Select **"Accessibility."**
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

## Super Admin Guide

### Super Admin Dashboard Overview

As a Super Admin, you manage the entire platform across all settlements and communities. Your dashboard includes everything available to admins, plus:

- **Settlement (Community) Management**: Add, edit, activate/deactivate, and upload settlements/communities.
- **Admin (Manager) Management**: Assign, create, edit, and remove community managers.
- **Category Management**: Add, edit, and delete event/service categories with color coding and multilingual support.
- **System-Wide Settings**: Configure platform-wide options and security.
- **Global Analytics**: View statistics and reports for all users, managers, and communities.

### 1. Managing Settlements (Communities)

#### 1.1. Adding or Editing a Settlement

1. Go to **"Settlement Management"**.
2. To add or edit a settlement:
   - **Search** for an existing settlement by name.
   - Click **"Add/Edit"** to add or edit a settlement manually.
   - Or click **"Upload"** to upload a new settlements CSV file (e.g., `settlements_list.csv`) for bulk updates.
     - Press **"Replace all"** to override the entire list with the uploaded file.
   - Assign a new Admin:
     - Enter the manager's email, username, and phone number.
     - The system will:
       - Create the user in Firebase Auth with a temporary password.
       - Send a password reset email.
       - Create the manager's profile in Firestore.
       - Assign the "Admin" role and link to the community.
     - Click **"Assign"**.

#### 1.2. Uploading Communities from a CSV File

- Use a structured CSV file with all community details.
- The system will automatically process and add communities to the database.
- Only successfully uploaded communities will be available for manager assignment.

#### 1.3. Managing Community Availability

- **Activate/Deactivate**: Toggle a community's availability (green = available, red = unavailable).
- **Filter**: View only available or unavailable communities.
- **Delete**: Remove a community from the available list (data is retained in the database; full deletion is not currently available).

#### 1.4. Search and Filter

- Search communities by name.
- Filter by status (available/unavailable).
- View detailed information for each community.

### 2. Managing Managers (Admins)

#### Managing Existing Managers

- Go to **"Admin Management"** or the "Admins" section in **"Settlement Management"**.
- **View**: See a full list of managers with details (name, email, phone, assigned community).
- **Edit**: Update manager details.
- **Delete**: Remove a manager's assignment (requires confirmation; does not fully delete the manager).
- See assignment status and the number of seniors in each community.

### 3. Advanced Visual Display

- **Community Cards**: Each community is shown as a card with status color (green/red) and number of seniors.
- **Visual Indicators**: Colored tags, icons for actions, and quick edit/delete buttons.
- **Detailed Models**: View and edit manager/community details and statistics.

### 4. Statistics and Reports

- **User Count**: See the number of seniors, active managers, and available communities.
- **Real-Time Reports**: Automatic updates, action history, and immediate display of changes.
- **Global Analytics**: View platform-wide statistics, including:
  - Total registered users
  - Active settlements
  - System-wide event participation

### 5. Security and Privacy

- **Access Permissions**: Only Super Admins can access these features. Identity verification is required for sensitive actions.
- **Activity Log**: All actions are logged for security.
- **Data Protection**: Confirmation required for sensitive actions, automatic backups, and change history retention.

### 6. Category Management

- **Add Category**: Go to the category management screen, click "Add Category," enter the name and translations, and select a color.
- **Edit Category**: Click "Edit" next to a category, change the name or color, and click "Save."
- **Delete Category**: Click "Delete" and confirm (ensure no items are associated before deleting).
- **Color Coding**: Each category has a color for easy identification.
- **Multilingual**: Categories support Hebrew (required) and English (required).

### 7. Additional Features and Limitations

- **File Management**: Use structured CSV files for bulk community management.
- **Responsive Design**: Works on all devices, with easy navigation and clear feedback.
- **Performance**: Fast loading, real-time updates, and system optimization.

## Accessibility Features

### Visual Accessibility

#### Font Size Adjustment

1. Click **"Settings"** → **"Accessibility"**
2. Choose your preferred font size:
   - **Small**: Default size (16px)
   - **Medium**: 20% larger (19px)
   - **Large**: 40% larger (22px)
   - **Extra Large**: 60% larger (26px)

### Language Support

#### Changing Language

1. Click the language selector in the top-right corner
2. Choose your preferred language:
   - **English**: Default language
   - **עברית**: Hebrew with right-to-left support

#### Right-to-Left (RTL) Support

- **Automatic Detection**: Interface adjusts automatically
- **Text Direction**: Text flows correctly for Hebrew
- **Layout Adjustment**: Buttons and menus align properly
- **Number Formatting**: Dates and times display correctly

### Mobile Accessibility

#### Responsive Design

- **Mobile-Friendly**: Works on all device sizes
- **Touch-Friendly**: Large buttons and touch targets
- **Zoom Support**: Pinch to zoom without breaking layout
- **Orientation Support**: Works in portrait and landscape

#### Contact Information

- **Your Settlement Admin**: First point of contact for most issues
- **Platform Support**: Available through the help section
- **Emergency Contact**: For urgent matters, contact your admin directly

#### Support Hours

- **Admin Support**: Available during business hours
- **Platform Support**: 24/7 automated help system
- **Emergency Support**: Available for urgent community matters

#### Before Contacting Support

1. Restart your browser
2. Clear your browser cache
3. Try a different device if possible

## Glossary

### Platform Terms

- **Admin**: Community administrator who manages events and users in a settlement
- **Dashboard**: Your personal homepage showing your activities and options
- **Event**: A community activity or gathering organized through the platform
- **Settlement**: A geographic community or area served by the platform
- **Super Admin**: System administrator who manages the entire platform

### User Roles

- **Retiree**: Community member who participates in events and exchanges services
- **Admin**: Settlement manager who coordinates activities and assists users
- **Super Admin**: Platform administrator who manages the entire system

### Event Terms

- **Category**: Type of event (Social, Educational, Health, etc.)
- **Participant**: Someone who has registered to attend an event
- **Registration**: Process of signing up to attend an event

### Service Terms

- **Service Request**: A request for help from another community member
- **Volunteer**: Someone who offers to provide help or services
- **Assignment**: Process of matching a volunteer with a service request
- **Completion**: When a service has been successfully provided

### Technical Terms

- **Browser**: Software used to access the internet (Chrome, Firefox, Safari, etc.)
- **Cache**: Temporary storage that helps pages load faster
- **Login**: Process of entering your account credentials
- **Password**: Secret code that protects your account
- **Username**: Your unique identifier on the platform

### Accessibility Terms

- **High Contrast**: Display mode that makes text easier to read
- **RTL**: Right-to-left text direction for Hebrew

### Time Banking Terms

*Note: Time Banking terms section appears to be incomplete in the original document*

## Conclusion

Golden Generation is designed to strengthen community bonds and support retirees through mutual assistance and social engagement. By participating in the time banking system, you can:

- **Build Connections**: Meet and interact with other community members
- **Share Skills**: Offer your expertise and learn from others
- **Stay Active**: Participate in events and activities
- **Get Help**: Receive assistance when you need it
- **Give Back**: Contribute to your community's well-being

### Getting the Most from the Platform

1. **Start Small**: Begin with simple activities and build up
2. **Be Active**: Regular participation helps you build relationships
3. **Be Patient**: Building trust takes time
4. **Ask for Help**: Don't hesitate to contact your admin or other users
5. **Stay Connected**: Check the platform regularly for new opportunities

### Community Guidelines

- **Be Respectful**: Treat all members with kindness and respect
- **Be Reliable**: Show up when you commit to help
- **Be Honest**: Report accurate time spent and received
- **Be Inclusive**: Welcome new members and help them get started
- **Be Safe**: Follow safety guidelines and report any concerns
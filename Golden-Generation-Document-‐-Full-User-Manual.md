# Software Documentation: Golden Generation Time Banking Platform

**Link to wiki/code:** https://github.com/Hala036/Golden-Generation.wiki.git

**External link to the site:** https://golden-generation.vercel.app

---

## 1. Introduction

### Purpose
Golden Generation is a web-based time banking platform designed to strengthen community bonds and support retirees through mutual assistance and social engagement. The platform enables community members to exchange services, participate in events, and build meaningful connections within their settlements.

### Target Audience
- **Primary Users:** Retirees aged 50 and above seeking community engagement and mutual support
- **Community Administrators:** Settlement managers responsible for coordinating local activities and user management
- **System Administrators:** Technical staff managing multiple communities and platform-wide settings

---

## 2. System Requirements

### Software Requirements
- **Languages Supported:** English and Hebrew (עברית) with full right-to-left (RTL) support
- **Browser Compatibility:** Updated versions of Chrome, Firefox, Safari, or Microsoft Edge
- **Internet Connection:** Stable broadband connection required for optimal performance

### Hardware Requirements
- **Screen Resolution:** Minimum 1024x768 pixels
- **Operating System:** Windows 10+, macOS 10.14+, or modern Linux distribution
- **Mobile Devices:** iOS 12+ or Android 8+ for mobile access

---

## 3. Installation Instructions

### Access Information
- **Website URL:** https://golden-generation.vercel.app
- **Installation Type:** No software installation required - web-based application
- **Access Method:** Direct browser access via the provided URL

### Special Instructions
1. **Bookmark the URL** in your browser for easy access
2. **Enable JavaScript** in your browser settings (required for full functionality)
3. **Allow cookies** from the domain for proper session management
4. **For mobile users:** Add the website to your home screen for app-like experience

---

## 4. User Instructions

### System Administrator Functions

#### 4.1 Settlement (Community) Management
**Purpose:** Add, edit, and manage communities across the platform

**Step-by-Step Process:**
1. **Access Settlement Management**
   - Log in as Super Admin
   - Navigate to "Settlement Management" from the main dashboard
   - View list of all communities with status indicators (green = active, red = inactive)

2. **Adding New Settlements**
   - Click "Add/Edit" button
   - Enter settlement details: name, location, description
   - Set community status (Active/Inactive)
   - Click "Save" to create the settlement

3. **Bulk Upload Communities**
   - Click "Upload" button
   - Select CSV file with community data (format: name, location, status)
   - Click "Replace all" to update entire community list
   - Verify successful uploads in the community list

4. **Managing Community Status**
   - Toggle availability using the status switch (green/red indicator)
   - Use filter options to view active or inactive communities only
   - Delete communities from available list (data retained in database)

#### 4.2 Administrator Assignment and Management
**Purpose:** Assign and manage community administrators

**Step-by-Step Process:**
1. **Assign New Admin**
   - Go to "Admin Management" section
   - Click "Assign New Admin"
   - Enter admin details: email, username, phone number
   - Select community assignment from dropdown
   - System automatically:
     - Creates user account in Firebase Auth
     - Sends password reset email to admin
     - Creates admin profile in database
     - Assigns "Admin" role and community link
   - Click "Assign" to complete

2. **Managing Existing Admins**
   - View complete admin list with details (name, email, phone, assigned community)
   - Edit admin information using "Edit" button
   - Remove admin assignments with "Delete" (requires confirmation)
   - Monitor admin activity and community statistics

#### 4.3 Category Management
**Purpose:** Manage event and service categories system-wide

**Step-by-Step Process:**
1. **Add New Category**
   - Navigate to "Category Management"
   - Click "Add Category"
   - Enter category name in both English and Hebrew
   - Select color code for visual identification
   - Click "Save" to create category

2. **Edit Existing Categories**
   - Click "Edit" next to desired category
   - Modify name, translations, or color
   - Click "Save Changes"

3. **Delete Categories**
   - Click "Delete" next to category
   - Confirm deletion (ensure no events are associated)
   - Category removed from system

#### 4.4 System-Wide Analytics and Reporting
**Purpose:** Monitor platform performance and user engagement

**Available Reports:**
- Total registered users across all communities
- Active settlements and their participation rates
- System-wide event participation statistics
- Service request completion rates
- User engagement metrics

### Community Administrator Functions

#### 4.5 Event Management
**Purpose:** Create, approve, and manage community events

**Step-by-Step Process:**
1. **Create Events**
   - Click "Create Event" from admin dashboard
   - Fill required fields:
     - Title (3-100 characters)
     - Category selection
     - Date and time (minimum 30 minutes duration)
     - Location (physical address or online link)
     - Description (up to 1000 characters)
     - Participant limit (1-1000)
     - Optional image upload (JPG/PNG/GIF/WebP, max 5MB)
   - Click "Create Event" to publish

2. **Approve User-Created Events**
   - Navigate to "Pending Approvals"
   - Review event details for community guidelines compliance
   - Click "Approve" or "Reject" with optional feedback
   - Users receive automatic notifications of decisions

3. **Manage Existing Events**
   - Edit events using "Edit" button (modify details, dates, participants)
   - Delete events with "Delete Event" (requires confirmation)
   - Monitor participant registration and attendance

#### 4.6 User Management
**Purpose:** Manage settlement members and their activities

**Step-by-Step Process:**
1. **View and Filter Users**
   - Go to "Retiree Management"
   - Browse all settlement members
   - Use dynamic filters based on sign-up fields:
     - Age, interests, skills, availability
     - Professional background, languages
     - Health considerations, transportation
   - Save frequently used filters for quick access

2. **User Communication**
   - Send announcements to all settlement members
   - Contact specific users for support or coordination
   - Monitor user activity and engagement levels

#### 4.7 Service Request Management
**Purpose:** Coordinate volunteer services and community assistance

**Step-by-Step Process:**
1. **Review Service Requests**
   - Access "Service Requests" from dashboard
   - View all pending requests in settlement
   - Assess urgency, complexity, and resource requirements

2. **Assign Volunteers Using Smart Matching**
   - Click on service request
   - Review system-generated volunteer matches based on:
     - Location proximity
     - Skill compatibility
     - Availability alignment
     - Interest overlap
   - Adjust matching weights if needed
   - Select best-matched volunteer
   - Click "Assign Volunteer"
   - Both parties receive automatic notifications

3. **Track Service Progress**
   - Monitor request status updates (Pending → Assigned → In Progress → Completed)
   - Follow up on completed services
   - Address conflicts or issues as needed
   - Generate service completion reports

### Regular User Functions

#### 4.8 Retiree User Guide
**Purpose:** Enable community members to participate fully in platform activities

**Key Functions:**
1. **Profile Management**
   - Edit personal information via "Settings" → "Edit Profile"
   - Upload profile picture (max 5MB, JPG/PNG/GIF/WebP)
   - Update interests, skills, and availability

2. **Event Participation**
   - Browse events by category, date, or location
   - Join events by clicking "Join" button
   - Leave events if unable to attend
   - View personal calendar with color-coded events

3. **Service Requests and Volunteering**
   - Submit help requests via "Request Help"
   - Register as volunteer in specific skill areas
   - Respond to available service requests
   - Track request status and volunteer assignments

4. **Communication**
   - Send messages to settlement members via "Messages"
   - Approve/decline incoming messages
   - Start phone calls through chat interface

### Permission Management

#### 4.9 User Role Hierarchy and Permissions
| Feature | Retiree | Admin | Super Admin |
|---------|---------|-------|-------------|
| Profile Management | ✅ View & Edit Own | ✅ View All in Settlement | ✅ View All System-wide |
| Event Participation | ✅ Join Events | ✅ Create/Edit Events | ✅ Create/Edit All Events |
| Event Creation | ❌ | ✅ Settlement Events | ✅ All Events |
| Volunteer Registration | ✅ Register as Volunteer | ✅ Assign Volunteers | ✅ Assign All Volunteers |
| Service Requests | ✅ Submit Requests | ✅ Manage Settlement Requests | ✅ Manage All Requests |
| User Management | ❌ | ✅ View Settlement Users | ✅ Manage All Users |
| Settlement Management | ❌ | ❌ | ✅ Add/Remove Settlements |
| Analytics | ❌ | ✅ Settlement Analytics | ✅ System-wide Analytics |
| System Settings | ❌ | ❌ | ✅ Configure Platform |

**Super Admin Permissions:**
- Full system access across all settlements
- Settlement creation and management
- Admin assignment and removal
- Category management
- Global analytics and reporting
- System-wide configuration

**Community Admin Permissions:**
- Settlement-specific user management
- Event creation and approval
- Service request coordination
- Settlement analytics
- Community communication

**Retiree User Permissions:**
- Profile management
- Event participation and creation (pending approval)
- Service requests and volunteering
- Community messaging
- Accessibility settings

**Permission Changes:**
- Only Super Admins can modify admin permissions
- Community Admins can manage user access within their settlement
- Users can modify their own profile and privacy settings

---

## 5. FAQs and Troubleshooting

### Common Issues and Solutions

**Q: Users cannot log in after password reset**
**A:** Ensure users check spam/junk folders for password reset emails. If not received, admin can manually resend reset link through user management panel.

**Q: Events not displaying correctly in Hebrew**
**A:** Verify browser language settings and ensure RTL support is enabled. Clear browser cache and refresh the page.

**Q: Smart matching algorithm not finding suitable volunteers**
**A:** Admin should review and adjust matching weights in Service Request Management. Consider expanding search criteria or manually assigning volunteers.

**Q: Mobile users experiencing layout issues**
**A:** Ensure users are using updated mobile browsers. Recommend adding website to home screen for optimal mobile experience.

**Q: Community members cannot see each other's profiles**
**A:** Verify users are assigned to the same settlement. Cross-settlement visibility is restricted by design for privacy.

**Q: File uploads failing (profile pictures, event images)**
**A:** Check file size (max 5MB) and format (JPG/PNG/GIF/WebP only). Ensure stable internet connection during upload.

---

## 6. Support

### Contact Information

**For Technical Issues:**
- **Platform Support:** Available through built-in help system (24/7 automated support)
- **System Administrator:** Contact through admin dashboard messaging system

**For Community Management:**
- **Settlement Admin:** First point of contact for community-specific issues
- **Admin Support:** Available during business hours through admin panel

**For Emergency Situations:**
- **Emergency Contact:** Contact settlement admin directly via phone
- **Emergency Support:** Available for urgent community matters

### Support Hours
- **Admin Support:** Monday-Friday, 9:00 AM - 5:00 PM (local time)
- **Platform Support:** 24/7 automated help system with FAQ database
- **Emergency Support:** Available for critical issues affecting community safety

### Before Contacting Support
1. **Clear browser cache** and restart browser
2. **Try different device** or browser if possible
3. **Check internet connection** stability
4. **Review user manual** for common solutions
5. **Verify user permissions** and role assignments

### Documentation Updates
This documentation is maintained and updated regularly. For the most current version, please refer to the project wiki at: https://github.com/Hala036/Golden-Generation.wiki.git

---

**Document Version:** 1.0  
**Last Updated:** January 2025  
**Platform URL:** https://golden-generation.vercel.app  
**Wiki Repository:** https://github.com/Hala036/Golden-Generation.wiki.git
# Night-Shift Architecture Documentation

## Overview
Night-Shift is a **local-first** job portal platform designed to streamline job seeking, employer interactions, and social networking within a **secure, SQLite-powered** system. It consists of multiple user roles with distinct functionalities and follows a modular, scalable approach.

---
## **System Architecture**

### **1. Authentication & Access Control**
- **Technology:** bcrypt (password hashing), JWT (session management), SQLite
- **Roles:**
  - **Admin**: Manages users, job listings, and analytics
  - **Employer**: Posts jobs, screens candidates
  - **Job Seeker**: Applies for jobs, tracks applications
  - **Social Interface**: Engages in networking, follows job trends
- **Security Features:**
  - Password hashing with bcrypt
  - API Key-based session authentication
  - Role-based access control

---
## **2. Job Seeker Module**
- **Profile Management:** Create/update profile, upload resume
- **Job Search Engine:**
  - Keyword & location-based filtering
  - AI-powered job recommendations (future scope)
- **Application Tracking:**
  - View application status in real-time
  - Automated notifications for updates
- **Interview Scheduling:** Calendar integration (future scope)

---
## **3. Employer Module**
- **Job Posting & Management:** Create, edit, delete listings
- **Candidate Screening:** Shortlisting & messaging system
- **Employer Branding:** Custom company profile
- **Applicant Interaction:** Send interview invites, track responses

---
## **4. Admin Panel**
- **User Management:**
  - Approve, suspend, or remove users
- **Content Moderation:**
  - Review flagged job posts & user reports
- **Analytics & Monitoring:**
  - System usage trends, job listing performance
- **Feature Control:** Enable/disable platform functionalities

---
## **5. Social Media Interface** (Toggleable by User Preference)
- **User Profiles:**
  - Detailed bios, interest-based fields, and profile photos
  - Status updates similar to WhatsApp
- **Discovery & Connections:**
  - AI-powered matchmaking (inspired by Tinder & Bumble)
  - Geolocation-based user discovery (like Happn & Grindr)
- **Communication Tools:**
  - Real-time chat (text, voice, video) similar to WhatsApp
  - Media sharing (images, videos, voice notes)
- **Content Sharing:**
  - Stories & posts inspired by Instagram & Snapchat
  - Live video streaming for real-time engagement
- **Privacy & Security:**
  - User-controlled visibility settings
  - Report & block features to ensure safety
- **Engagement Features:**
  - Likes, comments, and shares for community interactions
  - Event creation & participation

---
## **6. Database & Data Flow**
- **Technology:** SQLite (Local Storage)
- **Core Tables:**
  - `users` (stores user credentials & profiles)
  - `jobs` (stores job listings)
  - `applications` (tracks user applications)
  - `messages` (stores conversations between employers & seekers)
  - `activity_logs` (tracks user actions & flagged content)
  - `social_posts` (stores user-generated social content)
  - `user_locations` (stores geolocation data for social interactions and job searches)
  - `connection_requests` (tracks friend or connection requests between users)
  - `event_participation` (logs user engagement in events and networking meetups)
- **Indexing & Optimization:**
  - Search indexes on job titles & descriptions
  - Archival system for old listings

---
## **7. Sidebar Navigation**
The sidebar serves as the central navigation hub within the Night-Shift platform, ensuring quick access to key functionalities:
- **Home:** Redirects to the main dashboard
- **Job Search:** Filters and searches available job listings
- **Applications:** Tracks ongoing job applications
- **Messages:** Access direct chats and employer communications
- **Social Hub:** Toggleable module for social interactions and content sharing
- **Profile & Settings:** Manage user profile and app preferences
- **Admin Controls (For Admins Only):** Moderation, analytics, and platform settings

---
## **8. Notifications & Mobile App**
- **Push Notifications:**
  - Job application updates
  - New job recommendations
- **Mobile Interface:**
  - Streamlit-powered Android app
- **Real-Time Updates:**
  - Background tasks for job alerts

---
## **9. AI & Automation (Future Scope)**
- **Candlestick Pattern Recognition:**
  - If integrated with financial job analytics
- **Machine Learning for Job Matching:**
  - AI-based personalized job recommendations
- **NLP-Powered Resume Screening:**
  - Auto-match resumes with job descriptions
- **AI Fraud Detection:**
  - Identify fake job listings

---
## **10. Deployment & Local Setup**
- **Installation Guide:**
  - Clone repository
  - Install dependencies (`pip install -r requirements.txt`)
  - Run SQLite migrations
- **Local Development:**
  - Use `Flask/Django` for backend API
  - `React/Streamlit` for UI
  - `.env` for API key security

---
## **11. Contribution & Development Workflow**
- **Version Control:** GitHub Repository
- **Coding Guidelines:** PEP8 for Python, ESLint for JavaScript
- **Pull Request Workflow:**
  - Fork → Feature Branch → Pull Request → Review → Merge
- **Issue Tracking:** GitHub Issues & Milestones

---
## **Conclusion**
Night-Shift is built for scalability and modular growth, ensuring smooth job interactions and community engagement while prioritizing security and performance.

---
## **_Footer_**
© Night-Shift - All Rights Reserved. Maintained by BSetOp IT Solutions.


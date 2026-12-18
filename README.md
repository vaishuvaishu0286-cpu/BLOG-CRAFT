# Blog Application

## 1. Project Overview

The **Blog Application** is a modern, user-friendly web application that allows users to create, manage, publish, and explore blog posts. It provides a simple writing dashboard with a Markdown editor, live preview, draft management, publishing options, categories, tags, and user interaction features.

The application is designed to provide a smooth blogging experience for both content creators and readers.

## 2. Objectives

- Provide an easy-to-use platform for writing and publishing blogs.
- Allow users to manage their blog posts efficiently.
- Provide a Markdown editor with real-time preview.
- Organize blog posts using categories and tags.
- Allow readers to search, read, like, comment on, and share posts.
- Provide a dashboard to monitor blog activities.

## 3. Features and Functionalities

### 3.1 User Authentication

- User Registration
- User Login
- User Logout
- Forgot Password
- User Profile Management
- Change Password

### 3.2 Dashboard

- Display total number of blog posts.
- Display published posts.
- Display draft posts.
- Show recently created posts.
- Provide a quick-create-post option.
- Display basic blog activity statistics.

### 3.3 Blog Post Management (CRUD Operations)

- Create new blog posts.
- View all blog posts.
- Edit existing blog posts.
- Delete blog posts.
- Save posts as drafts.
- Publish blog posts.
- Schedule posts for future publication.

### 3.4 Markdown Editor

- Write blog content using Markdown.
- Live Preview while writing.
- Add headings and subheadings.
- Format text using bold and italic.
- Insert images and hyperlinks.
- Add code blocks.
- Display word count.
- Preview the final blog before publishing.

### 3.5 Categories and Tags

- Create blog categories.
- Add tags to blog posts.
- Edit and manage tags.
- Filter posts by category.
- Search posts using tags.
- Organize blogs based on topics.

### 3.6 Blog Reading Page

- Display blog title.
- Show featured images.
- Display author information.
- Show publication date.
- Display complete blog content.
- Show estimated reading time.
- Display related blog posts.

### 3.7 Search and Filter

- Search blogs by title.
- Search using keywords.
- Filter blogs by category.
- Filter by publication date.
- Sort posts from newest to oldest.
- Sort posts from oldest to newest.

### 3.8 User Interaction

- Like blog posts.
- Comment on blog posts.
- Share blog posts.
- Bookmark favourite posts.
- View and manage comments.

### 3.9 Settings

- Edit user profile.
- Update profile picture.
- Change password.
- Enable light mode and dark mode.
- Manage account preferences.

## 4. Application Pages

| Page | Description |
|---|---|
| Home | Displays available blog posts. |
| Login | Allows users to log in. |
| Register | Allows new users to create accounts. |
| Dashboard | Displays blog statistics and recent posts. |
| Create Post | Allows users to write new blogs. |
| Edit Post | Allows users to update existing blogs. |
| Post Details | Displays the complete blog article. |
| Profile | Displays user information. |
| Settings | Allows users to manage preferences. |

## 5. Technology Stack

### Frontend
- React.js
- Vite
- HTML5
- CSS3
- JavaScript

### Editor
- Markdown Editor
- Live Preview

### Backend (Planned)
- Node.js
- Express.js

### Database (Planned)
- MongoDB

### Development Tools
- Visual Studio Code
- npm
- Git and GitHub

## 6. Project Structure

```text
blog-app/
│
├── public/
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   ├── BlogCard.jsx
│   │   ├── MarkdownEditor.jsx
│   │   └── SearchBar.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── CreatePost.jsx
│   │   ├── EditPost.jsx
│   │   ├── PostDetails.jsx
│   │   ├── Profile.jsx
│   │   └── Settings.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
├── index.html
└── README.md
```

## 7. Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone <repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd blog-app
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

### Step 5: Open in Browser

Open the local URL displayed in the terminal, usually:

```text
http://localhost:5173/
```

## 8. Main Blog Post Data

Each blog post can contain the following information:

| Field | Description |
|---|---|
| Post ID | Unique post identifier |
| Title | Blog title |
| Content | Main blog content |
| Featured Image | Blog cover image |
| Author | Name of the author |
| Category | Blog category |
| Tags | Related keywords |
| Status | Draft or Published |
| Created Date | Date of creation |
| Updated Date | Last modified date |
| Published Date | Date of publication |

## 9. Future Enhancements

- AI-powered blog title suggestions.
- AI writing assistance.
- SEO optimization.
- Email notifications.
- Advanced analytics.
- Multiple authors and roles.
- Social media integration.
- Export blog posts as PDF.
- Responsive mobile-friendly interface.

## 10. Expected Outcome

The final application will provide a complete blogging platform where users can write, edit, organize, publish, and manage blog posts through an interactive dashboard. Readers will be able to explore articles, search for content, and interact with published posts.

## 11. Conclusion

The Blog Application aims to make content creation and management simple and efficient. By combining a Markdown editor, live preview, post management, categories, tags, and user interaction features, the application provides a complete blogging experience with scope for future improvements.

---

**Project Name:** Blog Application  
**Frontend:** React + Vite  
**Project Type:** Web Application  
**Status:** Development

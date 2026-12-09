MEDICARE – Medicine Reminder Platform (Frontend Demo)

A responsive medicine reminder platform designed to help users manage their medicines, track daily doses, monitor stock levels, and maintain medication history.

How to Run in VS Code
Download and extract medicine_reminder_platform.zip.
Open the extracted project folder in Visual Studio Code.
Locate the index.html file.
Open index.html in your browser.

Recommended method – Live Server:

Install the Live Server extension in VS Code.
Right-click index.html.
Select Open with Live Server.
Features
Dashboard overview.
Add, edit, and delete medicines.
Dose scheduling with Taken, Late, and Missed actions.
Medicine history and adherence score.
Estimated medicine run-out date based on stock and daily usage.
Low-stock indicators.
Caregiver details and demo escalation settings.
Browser notification permission request.
Responsive design for desktop and mobile devices.
Browser localStorage for saving demo data.
Important Limitations
This is a frontend prototype, not a production healthcare system.
Data is stored locally in the current browser.
No user authentication, backend, or database is currently connected.
Real background notifications and caregiver email/SMS alerts require a backend scheduler and notification service.
Marking a dose as Taken or Late reduces stock by one unit in this demo.
This application is not a replacement for professional medical advice.
Git Commands

git branch feature-delete task
git switch feature-delete-task
# add delete button in script.js

git add .
git branch-loginpage
git branch-checkout loginpage
git commit -m "Added delete task feature
git push -u origin feature-delete task

The next development phase can include:

Python Flask backend.
MySQL database integration.
User registration and login.
Secure medicine record management.
Automated medicine reminders.
Caregiver email and SMS notifications.
Real-time dose tracking.
Technologies Used
HTML
CSS
JavaScript
Browser localStorage
Git and GitHub

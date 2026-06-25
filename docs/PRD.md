College Basketball Team Management App - Project Documentation

1. Overview

• This application is a college basketball team management platform designed for coaches and
players.

• It provides role-based dashboards where players can track their performance and schedules,
while

• coaches manage players, matches, practice sessions, and tournaments.

2. User Roles

• Player – Access personal stats, match history, notifications, and team schedule.

• Coach – Manage players, schedule practices, add matches, track team analytics, and send
notifications.

3. Authentication System

• Secure login and signup using JWT authentication. Role-based authorization ensures that

• players and coaches access only their respective dashboards and features.

4. Player Profile Data

• Name, jersey number, position (PG/SG/SF/PF/C), height, weight, year, contact information,

• injury status, and profile photo.

5. Player Dashboard Features

• Profile overview

• Personal match statistics

• Performance analytics

• Upcoming practices and matches

• Calendar view

• Notifications from coach

6. Player Statistics Tracking

• Statistics recorded per match include points, assists, rebounds, steals, blocks,

• turnovers, field goal percentage, three point percentage, and free throw percentage.

• Season averages and performance trends are visualized using charts.

7. Coach Dashboard Features

• Team overview

• Player roster management

• Practice scheduling
• Match creation and result tracking

• Tournament management

• Team analytics

• Notification system

8. Player Management

• Coaches can view the entire roster, edit player details, update injury status,

• review individual statistics, and remove players if needed.

9. Match Management

• Coaches can add matches including opponent name, date, location, and match type.

• After completion, detailed statistics for each player can be recorded.

10. Calendar System

• Shared calendar for practices, matches, tournaments, and meetings.

11. Practice Session Scheduling

• Coaches schedule practices with date, time, location, and focus area.

12. Push Notification System

• Coaches send notifications about updates and schedules.

13. Tournament Management

• Coaches add tournaments with details and track schedules and results.

14. Team Analytics

• Team-level analytics such as average points per game, shooting efficiency.

15. Formation and Tactics Board

• Visual court board for designing formations.

16. Match History

• Review completed matches including scores and stats.

17. Attendance Tracking

• Players mark attendance; coaches analyze trends.

18. Injury Tracking

• Coaches update injury status and recovery timelines.

19. Leaderboards
• Display top performers in scoring, assists, rebounds, steals, and blocks.

20. File Sharing

• Coaches upload training plans, documents, and videos.

21. Technology Stack (Mobile App Version)

• Frontend (Mobile App): Flutter (Dart)

• Backend: Node.js, Express

• Database: PostgreSQL (via Supabase)

• Authentication & Backend Services: Supabase

• Notifications: Firebase Cloud Messaging (FCM)

• Charts & Analytics: fl_chart (Flutter)

• Calendar Integration: Flutter calendar packages

22. Key Value of the Project

• Demonstrates role-based systems, analytics dashboards, real-time notifications,

• calendar scheduling, and sports data management.
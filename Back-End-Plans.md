### Resources 
* [PostgreSQL](https://www.postgresql.org/docs/)
* [API](https://developer.blackboard.com/portal/displayApi)

### Settings Needed 
- [ ] Auto Login
- [ ] Max Download File Size (ie, don’t locally cache files that are too large)
- [ ] Default Course Page Option
- [ ] Graded Assignment Notification
- [ ] Missing Assignment Reminder
- [ ] List All courses
- [ ] List File tree for a course at a given level
- [ ] List Announcements
- [ ] List Grades
- [ ] List Discussion forum
- [ ] Refresh data

### Workflow for Login & Quizzes

Scraper -> [DB] -> [Personal API] -> Front End
WebSocket Server for Notifications and Updates <-> Front End
Front End -> Force Update

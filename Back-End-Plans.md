### TODO
* download sample queries
  * Setup our own LMS for testing?
  * Doesnt seem possible
* https://www.blackboard.com/try maybe lol
* https://bb.mwcc.edu/  - demo/demo
* https://bb.mwcc.edu/webapps/discussionboard/do/forum?action=list_threads&course_id=_790_1&nav=discussion_board_entry&conf_id=_881_1&forum_id=_1284_1# 

Reference:
https://developer.blackboard.com/portal/displayApi


***


### Settings
* How often to refresh
* Auto login / stuff
* Max file size to download (ie, don’t locally cache files that are too large)
* Ability to set default course page (main page or content)
* Notifications when assignments are graded
* Reminders about missing assignments


***


### Backend:
* List all courses
* List file tree for a course at a given level
* List announcements
* List grades
* List discussion forum
* Auto login
* Refresh data

Puppeteer for login + quizzes

Scraper -> [DB] -> [personal API] -> front end
Websocket server for notifications and stuff <-> front end
Front end -> force scraper to update

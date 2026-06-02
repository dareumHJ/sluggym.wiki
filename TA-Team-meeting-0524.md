Sprint 4 Planning and Feature Discussion

Date/Time: May 24, 2026, 1:01 PM PDT

Overall Summary

The team discussed Sprint 4 issue assignments, backend blockers affecting UI progress, and reviewed previous sprint tickets. They focused on improving the gym visit recommendation system based on equipment availability and discussed notification implementation options, including push notifications and related Apple developer account requirements. Code standard enforcement and a past security issue were also addressed.

Key Points

UI development is blocked by backend issues; backend changes for occupancy data are under review with 65 rows currently in the database
The recommendation system will rank workout times by percentage of equipment free, helping users choose optimal gym visit times based on historical data
Notification options include in-app and native push; the team clarified Apple developer account is not required for local testing but needed for production iOS push notifications
Code standards are being formalized; previous code will be reviewed without creating new tickets, and AI tools may assist in enforcement
A past issue allowing anonymous database modifications was identified and is believed to have been resolved

Action Items

Sangwoo to assign Sprint 4 issues to team members
Hajin to implement the database schema for equipment usage history to unblock recommendation feature development
Heidi to implement notification features using push notifications without requiring Apple developer account for local testing
Hajin to review previous code for compliance with new coding standards and share documentation with the team
Team to monitor and confirm resolution of the anonymous insert/modification issue in the equipment database
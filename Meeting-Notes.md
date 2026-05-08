
# Meeting 16: 05-May-2026

**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Mobile Chat Enhancement & Padding Handling
- Advanced Search & Community Features
- Bug Fixes & P1 Priority Issues
- Badge Display & Profile Tab Refinements
- Codecov Integration for Testing Coverage

## Decisions
- Mobile chat screens (ChatScreen, ChatRoomScreen) will implement proper bottom padding handling for improved layout consistency.
- Advanced tokenized search functionality will be enhanced for better community and service discovery.
- P1 bugs in web frontend will be addressed including profile settings, password validation, and tag filtering.
- Badge display system will be integrated with UI improvements across profile tabs.
- Codecov coverage reporting will be added for both backend and frontend to track testing coverage.
- Community banners and member visibility will be enhanced with better visual representation.

## Action Items
- Refactor chat screen padding to handle navigation bar height properly – **Yusuf** (Deadline: **05-May**)
- Implement advanced search with improved tokenization and query matching – **Sena** (Deadline: **02-May**)
- Fix P1 web frontend bugs (settings, password, tag filter, upvote counts) – **Sena** (Deadline: **07-May**)
- Enhance badge display components and profile tab UI details – **Sena** (Deadline: **08-May**)
- Set up Codecov integration for code coverage tracking – **Sena** (Deadline: **08-May**)
- Enhance community banners and improve member visibility in community pages – **Ayşenur** (Deadline: **02-May**)
- Add regression tests for new badge system implementations – **Ayşenur** (Deadline: **03-May**)



# Meeting 15: 01-May-2026

**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Mobile Chat Enhancements (Read Receipts, Unread Counts, Participant Management)
- Advanced Service Features (Capacity Warning, Status Indicators)
- Mobile UI Polish (Padding, Status Bar Awareness)
- Community Creation Features (Cover & Avatar Images)
- Badge System Implementation

## Decisions
- Chat functionality will be enhanced with read receipt tracking and unread message count display.
- Service pages will include capacity warnings and status bar indicators to inform users.
- Community creation flow will support cover image and avatar uploads for better visual representation.
- Discussion and event creation will include community selection and integration.
- New badge system encouraging community participation will be implemented.
- Mobile UI will be refined with proper status bar padding and back navigation handling.

## Action Items
- Implement read receipts and unread message count tracking in chat – **Yusuf** (Deadline: **01-May**)
- Add service capacity warnings and status indicators to detail pages – **Kenan** (Deadline: **02-May**)
- Enhance community creation with image uploads for cover and avatar – **Yusuf** (Deadline: **01-May**)
- Create discussion and event creation screens with community selection – **Yusuf** (Deadline: **01-May**)
- Implement enhanced search functionality with improved tokenization – **Sena** (Deadline: **02-May**)
- Design and implement new community engagement badges – **Kenan** (Deadline: **02-May**)
- Add map UI improvements including button positioning fixes – **Kenan** (Deadline: **02-May**)
- Add recommendation feature to mobile application – **Yusuf** (Deadline: **02-May**)

# Meeting 14: 28-Apr-2026

**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Mobile Navigation Refactor & Bottom Navigation Integration
- Map Screen UI Improvements (Filter Sheet, Content Scale)
- GitHub Actions Workflow for APK Builds
- Search Functionality Enhancement
- Community Feature Expansion (Discovery & Engagement)

## Decisions
- Mobile navigation will be completely refactored with BottomNav integration for improved user experience.
- Map screen functionality will be enhanced with loading overlays and improved filter options.
- Automated GitHub Actions workflow for APK building and uploading will accelerate mobile release cycle.
- Search functionality will be upgraded with tokenized query handling for better accuracy.
- Service detail screens will include status bars and enhanced comment display with user profile pictures.

## Action Items
- Complete mobile navigation refactor with BottomNav integration – **Yusuf** (Deadline: **28-Apr**)
- Enhance MapScreen with loading overlays, filter improvements, and back navigation – **Yusuf** (Deadline: **28-Apr**)
- Set up automated APK build and upload workflow in GitHub Actions – **Yusuf** (Deadline: **29-Apr**)
- Implement tokenized search functionality with improved matching logic – **Sena** (Deadline: **02-May**)
- Enhance ServiceDetailScreen with status bar, long date formatting, and location clickability – **Yusuf** (Deadline: **28-Apr**)
- Add community members API and DTOs for community-related features – **Ayşenur** (Deadline: **29-Apr**)


# Meeting 13: 25-Apr-2026

**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Mobile Communities Feature Completion
- Chat Functionality Enhancements (Group Chat, Search)
- Test Coverage & Frontend Unit Tests
- Community Association with Events & Discussions
- Documentation & PR Standards Implementation

## Decisions
- Mobile communities feature will be finalized with avatar and cover image support integrated into ProfileScreen.
- Group chat functionality with participant search and UI improvements will be the focus for next sprint.
- Frontend unit tests for utils, components, and contexts have been identified as a priority.
- Community association with events and discussions will provide richer content relationships.
- PR template documentation will establish consistent contribution standards.

## Action Items
- Complete mobile communities feature with ProfileScreen integration – **Yusuf** (Deadline: **27-Apr**)
- Implement group chat with user search API and participant management – **Yusuf** (Deadline: **28-Apr**)
- Add comprehensive frontend unit tests for all utility functions and components – **Sena** (Deadline: **29-Apr**)
- Associate communities with events and discussions for enhanced user engagement – **Sena** (Deadline: **29-Apr**)
- Review and standardize PR template for all future contributions – **Yusuf** (Deadline: **28-Apr**)
- Verify chat room UI fixes and message preview functionality – **Ayşenur** (Deadline: **28-Apr**)


# Meeting 12: 11-Apr-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Presentation #2 Content Strategy & Feature Selection
- Gap Analysis: Essential Missing Components
- Technical Fixes (Event System & Mobile PRs)
- Service Example Brainstorming
- Moodle Submission & Documentation Prep

## Decisions
- The following four main features will be demonstrated in Presentation #2: Recommendation System, Feedback with Images, Group Chat, and Event Features.
- The event editing flow on the mobile side will be restructured.
- The team will brainstorm a general "service example," and this concept will be clarified in the presentation.
- All tests will be reviewed, and existing bugs will be fixed as soon as possible.

## Action Items
- Open mobile PR (Pull Request) issues will be resolved by the end of today – **Yusuf** (Deadline: **11-Apr**)
- The feedback model and image upload flow will be retested today – **Kenan & Ayşenur** (Deadline: **11-Apr**)
- All remaining bugs will be fixed – **Sena** (Deadline: **11-Apr**)
- The agreed "Service Example" will be documented – **Kenan** (Deadline: **12-Apr**)
- All existing test cases and their coverage will be reviewed – **Ayşenur** (Deadline: **12-Apr**)
- The Event Attend issue will be fixed – **Kenan** (Deadline: **12-Apr**)
- A first draft of the report for submission will be prepared – **Sena** (Deadline: **12-Apr**)

# Meeting 11: 05-Apr-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Recommendation Feature Upgrades and New User Strategy
- Rating System Optimization
- Issue Review & Prioritization
- Ownership/UI Issues: Personal Ratings on Web Version
- Milestone Planning: Code Readiness for Presentation #2

## Decisions
- All active issues were reviewed, and minor prioritization changes were applied to align with the upcoming presentation.
- A new strategy for handling recommendations for newcomers was established to improve the initial user experience.
- The rating system logic will be refined to handle data more effectively.
- The specific issue regarding users seeing/managing their own ratings on the web version will be addressed in the current sprint.
- The team committed to completing all remaining tasks under the "Code Readiness for Presentation #2" milestone.

## Action Items
- Recommendation-related features will be completed and closed by **Ayşenur** until **06-Apr**.
- Open Android issues will be fixed and closed by **Yusuf** until **08-Apr**.
- Frontend testing implementation will be handled by **Sena** until **11-Apr**.
- Mobile notification system will be developed by **Kenan** until **11-Apr**.
- All team members will finalize their respective tasks for the **"Code Readiness for Presentation #2"** milestone by the next deadline.

# Meeting 10: 28-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Closed PRs Review Since Last Meeting
- Recommendation Feature Review
- Forum & Community Feature Discussion
- New Issues Review
- Mock Data

## Decisions
- Recommendation feature is on track; will be ready for Monday's class presentation.
- Forum and community milestone is created; design and requirements work will begin.
- Mock data will be expanded to better support testing.

## Action Items
- Recommendation PR will be opened by Ayşenur until 28-Mar.
- Recommendation PR will be reviewed by Kenan until 28-Mar.
- SRS and design for forum & community features will be prepared by Kenan until next meeting.
- Mock data will be increased by Yusuf until next meeting.

# Meeting 9: 24-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş

## Agenda
- Mobile App Progress Review
- Open Issue Status
- Search Bar Update
- Milestone Planning

## Decisions
- Mobile app issues from previous sprint are reviewed; blocking issues will be prioritized.
- Search bar enhancement design will be finalized this week.
- New milestone will be created for post-presentation features.

## Action Items
- Open mobile app issues will be reviewed and updated by Yusuf until 25-Mar.
- Search bar design will be finalized and PR will be raised by Sena until 26-Mar.
- Milestone for next phase will be created by Sena until 25-Mar.
- Remaining open issues from Milestone #1 will be reviewed and closed or carried over by Kenan until 25-Mar.


# Meeting 8: 17-Mar-2026
**Participants:** Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Mobile App
- Roadmap

## Decisions
- New milestones are created.
- Issues will be redistributed.

## Action Items
- Issues will be redistributed by Sena until 17-Mar.
- Open PR reviews will be completed by Ayşenur and Kenan until 17-Mar.
- Issues will be raised for mobile app by all team until 18-Mar.

# Meeting 8: 14-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Presentation Review
- Search Bar enhancement
- PR Reviews
- Mobile App
- Roadmap

## Decisions

- Code related issue will be distributed among the team.

## Action Items
- Open PR's will be reviewed by Ayşenur and Kenan until 16-Mar.
- Searchbar design will be made by Ayşenur until 18-Mar.
- Issues will be raised for mobile app by all team until 18-Mar.


# Meeting 7: 3-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Presentation Readiness
- Scenerio trial
- Milestone Submission Review

## Decisions

- Kenan and Yusuf will be presenters, Sena will watch the customer, Ayşenur will take the notes
- Next meeting will be on Saturday.

## Action Items
- Issues will be raised for discover refresh, mobile completed services visibility and top right corner button does not trigger review problem by Kenan until 12-Mar.
- RACI will be filled by Kenan until 9-Mar.
- Lots ofservices will be created by Ayşenur until 9-Mar.
- Rating visibility by name issue will be fixed by Sena until 8-Mar.

# Meeting 6: 3-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Monday Minutes Review
- Unit Test Addition for PR
- Scenerio
- apk release on GitHub

## Decisions

- Code reviews will be made from Mar-3 on.
- Scenerio will be clarified.
- apk will be added to Github.
- Next meeting will be on Mar-8 noon. 
- Unit test review

## Action Items
- Unit tests will be added by Sena until Mar-3.
- Scenerio will be clarified by Kenan until Mar-4.
- apk release will be added to Github by Yusuf until Mar-5.
- Issue will be raised for Android version by Kenan until Mar-3.
- Unit tests will be reviewed by Aysenur until Mar-5.

# Meeting 5: 1-Mar-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Project Overview
- Next steps for open issues
- SRS suggestions for mobile
- First Presentation Plan

## Decisions
Requirement add/remove decisions are made(details under action items).
MangoDB usability will be clarified with the customer.
Agreed issues will be opened.

## Action Items
Items below will be made by Kenan until end of Mar-1.
- FR8.3 will be removed.
- New req. for filtering on existing tags will be added.
- Raise issue for showing rating and 1 badge near to name.
- Issue will be raised for fuzzy location logic and landing page direction issue.
- Issues will be raised for 3.8, 5.7, 9.5 and NFR-15.
Items below will be made by Ayşenur until end of Mar-3.
- Issue will be raised for link to service problem on the profile.
- Handshake process will be investigated in detail and new design will be made.

- Open issues for mobile will be closed by Yusuf until Mar-3.
- Open issues for web that has milestone as Presentation #1 will be closed by Sena until Mar-3.





# Meeting 4: 24-Feb-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
Project Overview
Workplan for open issues
Review of initial mobile app on android studio

## Decisions
Profile and Event related issues will be prioritized
apk will be created and mobile tests will be kicked-off
Requirements will be revisited to make sure there are no gaps.

## Action Items
Web version fixes and enhancements for profile and events will be implemented by Sena until Mar-1.
First mobile version will be shared as apk by Yusuf until 25-Feb.
First mobile version will be tested by Ayşenur and issues will be raised until Mar-1.
Requirements will be revisited, new issues will be create by Kenan until 28-Feb.

# Meeting 3: 22-Feb-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
Issue review
Assignments
SRS clarifications
Possible enhancements

## Decisions
All issues are assigned to someone
Android app work will be kicked of on 22-Feb.
Bugs of backend and frontend for web will be fixed until 24-Feb.

## Action Items
All backend bugfixes will be made by Sena until 24-Feb.
Initial version of android app frontend will be created by Yusuf until 24-Feb. Issue #42
Few more issues will be created as noted during the class by Kenan until 23-Feb.


# Meeting 2: 17-Feb-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
Mockup Review
SRS
New feature
Project Review for Inheritance

## Decisions
- Mockup will be updated by Ayşenur until 20-Feb
- New fields when creating offers/needs, will be detailed in the next meeting.
- There will be at least 2 meetings each week.
- Next meeting will be on Thursday or Saturday.


## Action Items
- SRS will be updated by elicitation questions by Kenan until 20-Feb.
- SRS is inherited from Yusuf's SWE573 project, terminology check will be made, differences and gaps will be identified by Kenan until 20-Feb.
- Everybody will check Sena's project, find issues and potential improvements until 20-Feb.

# Mockup: 
- Tags(Interests) will be added to the profile
- Comments will be added under rating
- Map will be added
- Service name will be visible on the message
- Handsahke screen will be created
- 


# Meeting 1: 10-Feb-2026
**Participants:** Yusuf Savaş, Ayşenur Ünal, Sena Öz, Kenan Altunbaş  

## Agenda
- Backend selection  
- Create draft for elicitation questions  
- Define action items for the first week

## Decisions
- The team will start with an existing backend.
- Everyone will review: https://github.com/senaoz/SWE-573
- Elicitation questions will be reviewed and refined: https://github.com/senaoz/SWE-574/wiki/Elicitation-Questions  

## Action Items
- All members: Review backend structure by 16 Feb 2026
- All members: Review elicitation questions by 16 Feb 2026

## Open Points
- Check backend suitability for current requirements  
- Identify missing components or architectural gaps  

***


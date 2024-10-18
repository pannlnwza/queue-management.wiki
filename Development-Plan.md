# Queue Manager Project Development Plan

## Statement of Work

The project will produce a web application, Queue Manager, to manage queues for various settings such as businesses, government offices, and events. The application will be developed using the Django framework and will support cross-platform functionality, running on Windows, Linux, and macOS.

## Development Process

The development will use an iterative process, each lasting one week. Each iteration begins on Monday and ends on Sunday.


## Workflow
Each iteration begins on Monday and ends on Sunday. At the start of every iteration, the team reviews the documents to make updates. A goal for the iteration is specified in the Iteration Plan. Major work for the iteration is then defined and recorded in the plan.
#### Meeting Schedule:
- Weekly Standup: Monday, 4 PM - Review goals and tasks for the week.
- Code Review: Saturday, 4 PM - Review the week’s code and resolve technical challenges.

## Technology and Tools

- Django: The primary framework for the application.
- GitHub Wiki: For project documents.
- GitHub Project: For backlog management, iteration plans, and task boards.
- Discord and Line: Communication tool for the team.

## Timeline
| **Week** | **Major Work and Features**                                    |
|----------|---------------------------------------------------------------|
| 1   | Set up authentication system (login, signup).                  |
|          | Create the queue model with unique code generation.            |
|          | Implement queue creation by Queue Creators.                    |
|          | Allow participants to join queues using unique codes.          |
| 2   | Implement queue status display for participants.               |
|          | Set up participant positions in the queue.                     |
|           | Build the Your Queues page to show all queues created by the user and include options to edit them.|
|           | Allow Queue Creators to close their queues. |
|          |  Create an Edit Queue page pre-filled with current queue information.|
|          | Add a dashboard page for general type queues. |
| 3   | Implement queue management tools (adjust settings).            |
|          | Add functionality to remove participants from queues.          |
|          | Add notifications for participants when their turn is near. |
|          | Allow Queue Creators to notify participants.              |
| 4   | Add fixed queue templates for creator to choose.  |
|          | Improve user roles for Queue Creators and Participants.        |
|          | Add user profile settings for Queue Creators.                  |
| 5   | Implement service browsing for participants to view available queues. |
|          | Allow participants to search and filter queues.                |
| 6   | Conduct UI/UX improvements for both mobile and desktop.        |
|          | Fix compatibility issues across different browsers and devices.|
|          | Finalize testing and debugging of the entire system.           |





## Milestones
| **Iteration**  | **Milestone**                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------- |
| 1 | Basic queue management system and participant joining with unique codes, including authentication. |
| 2 | Your Queues page for managing queues.      |
|   | Edit Queue page for modifying queue details. |
|   | Queue closure functionality.|
|   | Dashboard page for general queue information.|
| 3 | Queue management tools for Queue Creators (adjust queue settings, remove participants, close queues). |
| 4 | Authentication system improvements, and user roles refinement (Queue Creators and Participants). |
| 5 | Service browsing feature for participants to view available queues they can join.              |
| 6 | Finalizing UI and UX improvements, compatibility fixes, and testing across different browsers. |


## Maintaining & Verifying Product Quality

- Code Reviews: Go through peer reviews before merging into the main branch.
- Automated Testing: Use GitHub Actions to run unit tests on every pull request.
- Logging: Use Django’s logging framework to log important events for diagnosis.


## Team Communication and Meetings
- Line: Primary tool for daily communication.
- Discord: For virtual meetings and screen sharing.
  

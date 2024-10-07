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
| **Week** | **Major Work and Features** |
| -------- | --------------------------- |
| **Week 1** | Create basic queue model, implement queue creation and participant joining via unique code. |
| **Week 2** | Implement user authentication (signup/login) and establish user roles (Queue Creators, Participants). |
| **Week 3** | Develop queue status display page. Add notifications for participants when their turn is near or ready. |
| **Week 4** | Implement queue management tools for Queue Creators (adjust queue settings, remove participants, close queue). |
| **Week 5** | Implement service browsing feature for participants to see available queues. Ensure smooth participant and queue creator interactions. |
| **Week 6** | Focus on UI/UX improvements. Conduct cross-browser and device compatibility testing, final system testing, and debugging. |



## Milestones
| Iteration | Milestone |
|-----------|-----------|
|     1     | Basic queue management and participant system working. |
|           | Users can create and join queues with a unique code. |



## Maintaining & Verifying Product Quality

- Code Reviews: Go through peer reviews before merging into the main branch.
- Automated Testing: Use GitHub Actions to run unit tests on every pull request.
- Manual Testing: Test during each iteration to check that features work as intended.
- Logging: Use Django’s logging framework to log important events for diagnosis.


## Team Communication and Meetings
- Line: Primary tool for daily communication.
- Discord: For virtual meetings and screen sharing.
  

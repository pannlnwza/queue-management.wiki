# Queue Manager Project Development Plan

## Statement of Work

The project will produce a web application, Queue Manager, to manage queues for various settings such as businesses, government offices, and events. The application will be developed using the Django framework and will support cross-platform functionality, running on Windows, Linux, and macOS.

## Development Process

The development will use an iterative process, each lasting one week. Each iteration begins on Monday and ends on Sunday.


## Workflow
Each iteration begins on Monday and ends on Sunday. At the start of every iteration, the team reviews the documents to make updates. A goal for the iteration is specified in the Iteration Plan. Major work for the iteration is then defined and recorded in the plan.

#### Meeting Schedule:
- **Weekly Standup**: Monday, 8 PM  
  - Review goals and tasks for the upcoming week.

- **Retrospectives**: Sunday, 8 PM  
  - Reflect on the progress made, discuss challenges, and identify improvements for the next iteration.

## Technology and Tools

- Django: The primary framework for the application.
- DaisyUI: A Tailwind CSS component library used to simplify and enhance the development and responsive user interfaces.
- GitHub Wiki: For project documents.
- GitHub Project: For backlog management, iteration plans, and task boards.
- Discord and Line: Communication tool for the team.

## Timeline
| **Week** | **Major Work and Features**                                    |
|----------|---------------------------------------------------------------|
| **1**   | Write documentation to track project progress, guidelines, and resources. |
|      | Set up the Django and project structure to support the queue system. |
|      | Develop the queue model that includes creating and managing queues with unique identification codes for participants to join. |
| **2**   | Implement queue joining functionality, allowing participants to join the queue. |
|      | Allow Queue Creators to edit their created queues, including changing details such as the queue name or description. |
| **3**   | Create a dashboard to provide Queue Creators an overview of their queues, participant status, and the ability to manage them. |
|      | Add tools for Queue Creators to modify queue settings, such as changing the queue's status (open/closed). |
| **4**   | Implement Google OAuth authentication to allow Queue Creators to log in. |
|      | Implement templates for various types of queues (e.g., restaurant, hospital, etc.), which adjust the queue's structure based on the category. |
| **5**   | Implement a QR code system that participants can scan to join a queue directly from their mobile device. |
|      | Build a participant-specific status page that is accessible after scanning the QR code, displaying real-time updates on the queue position and estimated wait time. |
| **6**   | Develop a system to send email notifications to participants when their turn is approaching or if any changes occur in the queue. |



## Milestones
| **Iteration**  | **Milestone**                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------- |
| **1** | Set up GitHub Wiki, initialize the Django project, and create a simple queue system with unique participant joining codes. |
| **2** | Enable participants to join queues and provide Queue Creators the ability to edit their queues. |
| **3** | Create a dashboard for Queue Creators, including tools to manage queues (edit settings, remove participants, etc.). |
| **4** | Integrate Google OAuth for secure login and implement different templates based on queue categories (restaurant, hospital, etc.). |
| **5** | Implement QR code generation for joining queues and build a status page for participants, accessible on mobile after scanning. |
| **6** | Send email notifications to participants as their turn approaches or when the queue status changes. |


## Maintaining & Verifying Product Quality

- Automated Testing: Use GitHub Actions to run unit tests on every pull request.
- Logging: Use Django’s logging framework to log important events for diagnosis.


## Team Communication and Meetings
- Discord: Primary tool for daily communication, virtual meetings, and screen sharing.
- Line: Emergency contact if a team member cannot be reached on Discord.

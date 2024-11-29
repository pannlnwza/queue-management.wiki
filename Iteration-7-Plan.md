# Iteration 7 Plan
## Goal for the Iteration
This iteration will enhance the user experience by adding new features for queue management, introducing better control over queue operations. It will also introduce real-time updates via WebSockets for the status page.

## Milestones
1. Implement a fullscreen page for managing the queue.
2. Add features to handle participants who don't show up.
3. Improve UI of the home page and browse queues page.
4. Create better management and filtering of participant statistics.
5. Implement notifications for participants via email.
6. Refactor and clean up the codebase, including unused classes, functions, and methods.
7. Integrate Amazon AWS S3 for file storage.
8. Fix bugs related to image uploading and queue creation.
9. Introduce WebSockets for real-time updates on the status page.

## Features to Implement
1. Develop a fullscreen page to give managers a comprehensive view of the queue for easier management.
2. Implement a feature where there is no warning when participants leave the queue, especially in scenarios where it causes changes in statistics or queue order.
3. Implement a button to mark participants who fail to show up, and handle their data accordingly in the system.
4. Update the statistics page to include a filter by date, making it easier for queue managers to analyze performance over time.
5. Refactor the Participant and Queue models to extract common methods for generating codes, and break down models into separate files for better organization.
6. Set up Amazon AWS S3 to handle the storage of uploaded images and announcement sound files, optimizing performance and scalability.
7. Implement logic to prevent users from joining a queue if it is closed, with proper notifications or warnings displayed.
8. Introduce WebSockets to the status page for real-time updates on queue positions, participant statuses, and resource availability, ensuring that queue managers and participants are always up to date.
9. Implement a warning message on the welcome page and the kiosk page when the queue is closed, preventing any confusion for participants.


## Acceptance Criteria
1. Participants who don't show up can be marked, and their data is handled correctly.
2. The integration with AWS S3 is successful, and all image and sound files are stored and served properly from the cloud.
3. Participants can only join the queue when it is open; appropriate warnings are shown when trying to join a closed queue.
4. WebSocket integration ensures real-time updates for the status page, providing live information on queue and resource statuses.
5. The home page UI is improved, and nearby queues are displayed for the users.
6. Refactored code is cleaner, with methods extracted from the Participant and Queue models, and classes and functions are better organized across files.


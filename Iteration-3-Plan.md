# Iteration 3 Plan
## Goal for the Iteration
The goal for this iteration is to enhance the functionality of the queue management system by providing real-time updates, automating queue status calculations, adding a limit on queue capacity, and implementing notifications to ensure participants are aware of their position and estimated wait times.

## Milestones
1. Show estimated wait times for each queue directly on the index page.
2. Implement a system to automatically determine the status of a queue based on the number of participants (Normal, Busy, Very Busy, Full) and the status should update automatically as participants join or leave.
3. Allow Queue Creators to set a capacity limit when creating or editing a queue.
4. Implement notifications to alert participants when their turn is approaching.

## Features to Implement
1. Calculate the estimated wait time based on the average time per participant and the number of participants.
2. A method to update the queue status automatically as participants join or leave.
3. Add a field for queue capacity in the queue creation form and implement a logic to prevent participants from joining a queue that has reached its capacity.
4. Use JavaScript polling to periodically check for position updates.
5. Provide a UI for Queue Creators to send messages or updates to participants.


## Acceptance Criteria
1. The index page displays the estimated wait time for each queue based on real-time data.
2. Users and Queue Creators can see the updated status (Normal, Busy, Very Busy, Full).
3. Queue Creators can set a capacity when creating a new queue, and participants cannot join a queue once it is full, with a message displayed indicating that the queue is at capacity.
4. Attempts to join a full queue result in a message showing that the queue is full.
5. Queue Creators can send updates (not live chatting) to participants through the dashboard.
6. Notifications are sent to participants when they are nearing their turn in the queue.
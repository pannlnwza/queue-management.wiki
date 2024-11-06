# Iteration 5 Plan
## Goal for the Iteration
Enhance user experience and system flexibility by improving UI components, adding queue categorization, generating QR codes for queue status page, and introducing participant notifications to improve wait time transparency.

## Milestones
1. Reimplement the "Create Queues" page using DaisyUI components.
2. Improve the UI of the "Browse Queues" page for better user navigation and visual consistency.
3. Implement a handler for categorizing queues based on their types (restaurant, bank, hospital).
4. Add location details to each queue for better accessibility and identification.
5. Build a manager page for different queue categories, making it adaptable to the needs of each category.
6. Develop a QR code generator for each participant.

## Features to Implement
1. Design a DaisyUI-based interface.
2. Develop a handler that assigns queue categories to each queue.
3. Add location for queues.
4. Build category specific manager views for ease of access and management.
5. Create a notification feature to alert participants about their turn.
6. Implement a QR code generator for participant access and status checking.


## Acceptance Criteria
1. Queue creation and browsing pages display consistently with DaisyUI components.
2. Queues are properly categorized, with location and manager views to each category.
3. Participants have unique queue numbers, and notifications trigger as participants turn is near.
4. QR codes link correctly to queue status and participant position.
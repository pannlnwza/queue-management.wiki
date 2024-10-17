# Iteration 2 Plan
## Goal for the Iteration
Migrate the queue management system from Django templates to Next.js for the front-end and Django REST Framework for the back-end, maintaining all current functionality. The focus is on setting up the new stack rather than adding new features.

## Milestones
1. Set up a Next.js project and integrate it with the existing Django REST Framework back-end.
2. Migrate user authentication to use Next.js and DRF.
3. Migrate existing front-end views to Next.js pages.

## Features to Implement
1. Implement REST API endpoints for retrieving the list of queues, retrieving queue details, creating a new queue, joining a queue using a code.
2. Set up Next.js front-end project with pages for queue list and queue details.
3. Implement user authentication flow using Next.js and connect it with the Django REST API.
4. Update existing Django views to support API responses for Next.js.

## Acceptance Criteria
1. Users can log in and log out through the Next.js front-end using the DRF back-end.
2. Users can view a list of queues they have joined or created using Next.js.
3. Queue creation and joining can be done through the Next.js interface and interact with the DRF back-end.
4. All existing functionality is retained with the new architecture, and the front-end and back-end communicate correctly through APIs.
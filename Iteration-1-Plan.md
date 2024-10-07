# Iteration 1 Plan
## Goal for the Iteration
Implement a basic queue management system where authenticated users can create queues with unique codes, and participants can join queues using the provided code.

## Milestones
1. Create the Domain Diagram for Iteration 1.
2. Users can sign up and log in to the system.
3. Authenticated users (Queue Creators) can create queues with a unique code.
4. Participants can join queues using the unique code provided by the Queue Creator.

## Features to Implement
1. Implement user signup, login, and logout using Django's built-in authentication system.
2. Allow authenticated users to create a queue with a unique code.
3. Design a form for Queue Creators to enter name and description.
4. Allow participants to join a queue by entering a code.

## Acceptance Criteria
1. Users can sign up, log in, and log out.
2. Only authenticated users can create a queue.
3. Participants can join a queue using the code.
4. The participant is added to the queue and their position is assigned based on the number of participants in the queue.
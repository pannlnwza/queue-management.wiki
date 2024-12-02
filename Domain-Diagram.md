## Iteration 1 Domain Model
![Screenshot 2024-10-08 012707](https://github.com/user-attachments/assets/e39a42e0-6f9e-414f-b4f4-3f749477511f)

- `User` represents Django's built-in user model.
- `UserProfile` extends the User model, with the user's information. Each UserProfile is linked to a specific User, with a one-to-one relationship.
- `Queue` represents a queue that users can create. Each Queue is linked to a User, allowing a user to create multiple queues, but each queue is owned by one user.
- `Participant` represents a user who has joined a queue, storing information about their position in the queue, the time they joined, and their current status in the queue. Each Participant is linked to a User and a Queue, allowing a user to join multiple queues and a queue to have multiple participants.

## Iteration 5 Domain Model
![domain](https://github.com/user-attachments/assets/120d7136-1092-4a04-afe2-7475d95d8dd8)

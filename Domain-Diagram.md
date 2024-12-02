## Iteration 1 Domain Model
![Screenshot 2024-10-08 012707](https://github.com/user-attachments/assets/e39a42e0-6f9e-414f-b4f4-3f749477511f)

- `User` represents Django's built-in user model.
- `UserProfile` extends the User model, with the user's information. Each UserProfile is linked to a specific User, with a one-to-one relationship.
- `Queue` represents a queue that users can create. Each Queue is linked to a User, allowing a user to create multiple queues, but each queue is owned by one user.
- `Participant` represents a user who has joined a queue, storing information about their position in the queue, the time they joined, and their current status in the queue. Each Participant is linked to a User and a Queue, allowing a user to join multiple queues and a queue to have multiple participants.

## Iteration 5 Domain Model
![domain](https://github.com/user-attachments/assets/120d7136-1092-4a04-afe2-7475d95d8dd8)
- `User`: Represents Django's built-in user model.  
- `UserProfile`: Adds additional user-specific details to the `User` model. Each `UserProfile` is uniquely associated with a `User` through a one-to-one relationship.  
- `Queue`: Represents a queue created by a user. While each queue is owned by a single user, a user can manage multiple queues.  
- `QueueLineLength`: Tracks the number of people in a queue at a specific time.  
- `RestaurantQueue`: Represents queues specifically for restaurants.  
- `BankQueue`: Represents queues specifically for banks.  
- `HospitalQueue`: Represents queues specifically for hospitals.  
- `Participant`: Represents a user who has joined a queue. This model stores details such as the user's position in the queue, the time they joined, and their current status. Each participant is linked to both a `User` and a `Queue`, allowing users to join multiple queues and each queue to have multiple participants.  
- `RestaurantParticipant`: Represents participants in restaurant queues.  
- `BankParticipant`: Represents participants in bank queues.  
- `HospitalParticipant`: Represents participants in hospital queues.  
- `Resource`: Represents resources associated with a queue.  
- `Table`: Represents resources specific to restaurant queues.  
- `Counter`: Represents resources specific to bank queues.  
- `Doctor`: Represents resources specific to hospital queues.  
- `Notification`: Represents notifications sent to users about queues they have joined.  

## Initial Software Class Diagram

<img width="1477" alt="Screenshot 2567-11-01 at 18 29 24" src="https://github.com/user-attachments/assets/e15afa46-7612-4cdf-8f3a-37dcb0474076">

## Final Software Class Diagram
![queue_final](https://github.com/user-attachments/assets/9eeba821-8b0b-47aa-ac17-ada03a21cbb9)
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

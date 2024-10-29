## Roles

### 1. **Customer**
   A person who uses the application to stay informed about their queue position, estimated wait time, and other related information.

### 2. **Queue Manager**
   A business owner who uses the application to streamline queue management for their business.

---

## **Customer User Story**

| **User Story: Customer**                                         | **Acceptance Criteria** |
|------------------------------------------------------------------|--------------------------|
| 1. I want to use the application without needing to sign up or log in. | I can access the service without registration. |
| 2. I want to join a queue and receive notifications/queue information on my phone. | I can scan the QR code provided by the **Queue Manager** to join the queue and be redirected to a queue status page with live updates. |
| 3. I want to see my position and estimated wait time in the queue. | After joining, I am shown my current position in the queue and estimated wait time, with regular updates. |
| 4. I want to receive alerts when my turn is close. | I receive a notification when my position is near the front of the queue, allowing me time to prepare. |
| 5. I want to leave the queue at any time and from anywhere. | I can leave the queue immediately, and my position is removed. |

---

## **Queue Manager User Story**

| **User Story: Queue Manager**                                    | **Acceptance Criteria** |
|------------------------------------------------------------------|--------------------------|
| 1. I want to use the queue management app.                       | I can sign up via Google authentication or register normally through the signup page. |
| 2. I want to create a queue for my business.                     | On the queue creation page, I can enter details such as name, description, category, and queue capacity. |
| 3. I want to generate a unique QR code for each queue. | Each queue I create automatically generates a QR code that customers can scan to join. |
| 4. I want to see real-time information about customers in the queue. | I can view each customer's position, wait time, and estimated service time in real time. |
| 5. I want to notify customers of any delays or changes in their estimated wait time. | I can send notifications to everyone in the queue if there are changes, so customers stay informed. |
| 6. I want to manually adjust the queue (move, prioritize, or remove customers). | I have options to rearrange, prioritize, or remove customers based on specific needs. |
| 7. I want to end or reset a queue when necessary. | I can close a queue or reset it after all customers have been served, freeing it for future use. |

---

# Iteration 4 Plan
## Goal for the Iteration
To improve the joining experience with a kiosk interface that enables queue entry without an account. Optional email input allows participants to receive status notifications without needing to log in.
## Milestones
1. Modify the participant model, so they don't have to sign up to join a queue.
2. Build a kiosk interface allowing participants to join in front of the store and QR code generation.
3. Develop a participant detail page to show position and wait time, with real-time updates.
4. Add notification options for participants who enter an email when joining, including alerts and emails.
5. Simplify the joining process by allowing participation without an account.

## Features to Implement
1. Modify the participant model to include optional email input.
2. Adjust the join_queue logic to generate positions, assign unique QR codes, and handle optional email.
3. Add a form to kiosk.html with fields for participant name and optional email.
4. Update kiosk_view to add participants to the next position, generate a QR code.
5. Develop a participant_detail view and template to show details like queue name, position, estimated wait time, and status.


## Acceptance Criteria
1. Users can join a queue via the kiosk without creating an account. If an email is provided, participants receive status notifications via email.
2. Submitting the form in kiosk adds the participant to the queue and generates a unique QR code for tracking.
3. Kiosk interface generates QR codes for participants, and emails are sent if the email field is filled.
4. Real-time updates appear on the participant detail page.
5. The participant detail view display participant specific information, including queue name, position, estimated wait time, and status.
6. Email notifications are triggered for participants providing an email, notifying them of queue status.
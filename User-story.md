# Project requirements
## User Story 1: Voting in a Poll
**As a user, I want to vote on a poll, so that my opinion is counted.**

### Acceptance Criteria:
1. I can view a list of poll questions.
2. I can click on a poll question to see the available choices.
3. I can select a choice and submit my vote.
4. I receive feedback confirming my vote has been recorded.
5. After submitting, I am redirected to a results page displaying the updated vote counts.

---

## User Story 2: Handling Invalid Vote Submission
**As a user, I want to receive an error message if I submit a vote without selecting a choice, so that I can correct my mistake.**

### Acceptance Criteria:
1. If I attempt to submit a vote without selecting a choice, I see an error message informing me that a choice is required.
2. The poll question page reloads with my previous choices still visible, allowing me to correct my mistake.

---

## User Story 3: Viewing Poll Results
**As a user, I want to view the results of a poll after voting, so that I can see the current standings.**

### Acceptance Criteria:
1. After I vote, I am redirected to a results page showing each choice and the number of votes it has received.
2. The results update in real-time, reflecting all votes cast up to that point.
3. I can access the results without voting by clicking a "View Results" button.

---

## User Story 4: Invalid Choice Error Handling
**As a user, I want to receive a clear error message if I try to vote with an invalid choice, so that I understand what went wrong.**

### Acceptance Criteria:
1. If I submit a vote with an invalid or non-existent choice (e.g., due to tampering with the form), I see an error message stating that the choice is not valid.
2. The poll question page reloads, allowing me to try again with a valid choice.

---

## User Story 5: Poll List Navigation
**As a user, I want to browse a list of active polls, so that I can choose a poll to vote in.**

### Acceptance Criteria:
1. I can view a list of all active poll questions.
2. Each poll has a link to its respective voting page.
3. I can see whether I’ve already voted on a poll and view its results without voting again.

---

## User Story 6: Mobile-Friendly Poll Interface
**As a mobile user, I want the poll interface to be mobile-friendly, so that I can easily vote using my phone.**

### Acceptance Criteria:
1. The poll question and choices are displayed clearly on a mobile device.
2. Buttons and form elements are easy to interact with on smaller screens.
3. The results page displays well on mobile, with readable text and proper layout.

---

## User Story 7: Poll Creation (Admin)
**As an admin, I want to create new polls with questions and multiple choices, so that I can gather votes on various topics.**

### Acceptance Criteria:
1. I can log into an admin panel to manage polls.
2. I can create a new poll by providing a question and associated choices.
3. I can edit existing polls (e.g., updating the question or choices).
4. I can delete polls when they are no longer needed.

---

## User Story 8: Error-Free Submission with Messages
**As a user, I want to receive feedback after submitting my vote, so that I know whether my submission was successful.**

### Acceptance Criteria:
1. Upon successfully submitting a vote, I receive a confirmation message like "Your vote has been recorded."
2. If an error occurs (e.g., no choice selected), I receive an appropriate error message (e.g., "You didn't select a choice.").

## User Story 9: Poll Result Sorting
**As a user, I want to view poll results sorted by the number of votes, so that I can quickly see which option is the most popular.**

### Acceptance Criteria:
1. After voting, the results page displays the poll choices sorted in descending order by the number of votes.
2. The most popular choice appears at the top of the list.
3. Each choice shows the number of votes it has received next to the choice name.

---

## User Story 10: Restricting Duplicate Votes
**As a user, I want to be restricted from voting multiple times on the same poll, so that the results are fair and accurate.**

### Acceptance Criteria:
1. I can only vote once on each poll.
2. If I attempt to vote again on the same poll, I receive a message stating that I have already voted.
3. After voting, I can still view the results of the poll, but the voting options are disabled.

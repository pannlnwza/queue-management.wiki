## What Went Well
1. The system successfully sends notifications to participants when it's their turn, ensuring they stay informed about their queue position and updates.
2. Key features like participant status updates and email notifications were implemented and are functioning as expected.

## What Went Wrong
1. The use of server-sent events (SSE) causes the web to freeze when opening the page with multiple events from different pages, leading to performance issues.

## Improvements for Future Iterations
1. Switching from server-sent events to WebSockets will improve performance and responsiveness, especially for pages with multiple event streams.

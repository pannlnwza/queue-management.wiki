## What Went Well
1. The system successfully sends notifications to participants when it's their turn, ensuring they stay informed about their queue position and updates.
2. Key features like participant status updates and email notifications were implemented and are functioning as expected.

## What Went Wrong
1. The use of server-sent events (SSE) causes the web to freeze when opening the page with multiple events from different pages, leading to performance issues.
2. The dark mode feature was not stable across all pages, so we decided to remove it.
3. The announcement TTS sound could not be found when deployed, causing issues with sound playback.

## Improvements for Future Iterations
1. Switching from server-sent events to WebSockets will improve performance and responsiveness, especially for pages with multiple event streams.
2. Reintroduce the dark mode feature once it is fully tested and stable across all pages, ensuring a consistent user experience.
3. Use AWS S3 to host the announcement TTS sound and image files, ensuring reliable access and playback across different environments.
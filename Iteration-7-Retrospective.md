## What Went Well
1. WebSocket integration successfully resolved the performance issues, with no lag when handling multiple real-time events.
2. The transition from server-sent events to WebSocket improved responsiveness and stability across pages.
3. AWS S3 worked smoothly for storing both images and audio files, optimizing storage and performance.

## What Went Wrong
1. Google OAuth authentication does not work properly on the deployed web version, causing issues for users trying to log in via their Google accounts.
2. We found several bugs during deployment that need to be addressed.

## Next Steps
1. Investigate and resolve the issue with Google OAuth authentication in the deployed environment to ensure smooth login functionality.
2. Continue addressing any bugs found during deployment and implement thorough testing to ensure system stability before final release.
## What Went Well
1. WebSocket integration successfully resolved the performance issues, with no lag when handling multiple real-time events.
2. The transition from server-sent events to WebSocket improved responsiveness and stability across pages.
3. AWS S3 worked smoothly for storing both images and audio files, optimizing storage and performance.

## What Went Wrong
1. Google OAuth authentication does not work properly on the deployed web version due to a mismatch between the protocol in the redirect URI. Although the correct `https` URI is set in Google, the redirect is being made with `http`, causing the authentication process to fail.
2. We found several bugs during deployment that need to be addressed.

## Next Steps
1. Investigate and resolve the mismatch in the redirect URI to ensure that both the deployed environment and Google OAuth configuration use `https` consistently for the authentication process.
2. Continue addressing any bugs found during deployment and implement thorough testing to ensure system stability before final release.

---

## Post-Iteration 7: Fix for OAuth Mismatch Protocol Issue

After iteration 7, we encountered an issue where the Google OAuth redirect URI was using `http` instead of `https`, causing the authentication process to fail. To resolve this issue:


**Set the protocol in `settings.py`**:
   Add the following line to force `https` for all URLs:
   ```python
   ACCOUNT_DEFAULT_HTTP_PROTOCOL = 'https'
   ```

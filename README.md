# YouTube Comment Assistant

A responsive Progressive Web App (PWA) that can be used in desktop browsers and installed on Android from Chrome. It uses the official YouTube Data API and the channel owner's Google OAuth authorization.

## Features in this starter

- Like newly discovered published top-level video comments.
- Reply using one fixed message or an AI-generated response.
- Poll for new comments every 60 seconds (minimum configured interval: 30 seconds).
- SQLite deduplication so a comment is not processed again after a successful/failed attempt.
- Dashboard, activity history, pause/resume, and manual check.
- No Google password collection; OAuth tokens remain on the server.

## Important limitations

- This is a starter project, not a hosted/deployed service. It does not connect to a channel until you configure Google OAuth and the owner signs in.
- The YouTube Data API does not provide a general-purpose webhook for every new comment; this app polls periodically. A comment can therefore take roughly one polling interval or longer to be handled.
- It processes published top-level video comments from the channel. It does not currently process replies to comments, held-for-review comments, livestream chat, or YouTube Community posts.
- YouTube API quota, OAuth verification/testing restrictions, and API policies apply. Google may require OAuth consent-screen configuration and app verification before broad public use.
- The app should be hosted on HTTPS for production. Do not expose it publicly with the default in-memory session store; configure a production session store, secure cookies, backups, and access control before deployment.
- Auto-replying to every comment can feel repetitive or spammy. Consider turning replies off for duplicate/empty comments and periodically reviewing activity.

## 1. Requirements

- Node.js 20+
- A Google Cloud project with **YouTube Data API v3** enabled
- OAuth 2.0 Client ID of type **Web application**
- (Optional) OpenAI API key for AI-generated replies

## 2. Google OAuth setup

1. Open https://console.cloud.google.com/
2. Create/select a project.
3. Enable **YouTube Data API v3** in APIs & Services → Library.
4. Configure the OAuth consent screen. Add the app name and support email. While the app is in Testing, add the channel owner's Google account as a test user.
5. Create an OAuth Client ID → Web application.
6. Add this Authorized redirect URI exactly:
   `http://localhost:3000/auth/google/callback`
7. Copy the Client ID and Client Secret into `.env`.

For public production use, add the production callback URI too and complete Google's applicable verification process. OAuth scope used: `youtube.force-ssl` (required for liking/replying) and `youtube.readonly`.

## 3. Run locally

```bash
npm install
cp .env.example .env
```

Fill in `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and a long random `SESSION_SECRET`. Then:

```bash
npm start
```

Open http://localhost:3000, choose **Connect YouTube**, and sign in as the channel owner. Save reply settings, then turn on Automation.

For AI replies, add `OPENAI_API_KEY` to `.env` and restart the server. The key is used only by the backend; never put it in browser JavaScript.

## 4. Install on Android

Deploy the app on an HTTPS domain, open that domain in Chrome on the Android phone, tap ⋮ → **Install app** or **Add to Home screen**. It will appear like an app and share the same server-side settings and automation. This starter is a PWA, not a signed Play Store APK.

## 5. Production checklist

- HTTPS only; set `NODE_ENV=production`.
- Replace express-session's default MemoryStore with a persistent production session store.
- Add authentication/authorization for the dashboard; do not leave it publicly accessible.
- Use a persistent encrypted token store and rotate session secrets.
- Restrict allowed origins, add CSRF protection, and add request rate limits.
- Configure Google OAuth authorized origins/redirect URI for your HTTPS domain.
- Monitor API quota and errors.
- Keep an emergency pause control.
- Never share `.env`, OAuth client secret, database, or token data.

## API behavior

- Read comments: `commentThreads.list` with `allThreadsRelatedToChannelId`.
- Like a comment: `comments.update` with `snippet.viewerRating = "like"`.
- Reply: `comments.insert` with `snippet.parentId` and `snippet.textOriginal`.

Official documentation:
- https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list
- https://developers.google.com/youtube/data/reference/rest/v3/comments/update
- https://developers.google.com/youtube/data/reference/rest/v3/comments/insert
- https://developers.google.com/youtube/data/guides/authentication

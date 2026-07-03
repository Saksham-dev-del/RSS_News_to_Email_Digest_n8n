# Troubleshooting Guide

## Gmail credential error
Reconnect Gmail OAuth2 credential and check Google Cloud OAuth consent screen.

## Error 400 redirect_uri_mismatch
Copy OAuth Redirect URL from n8n credential screen and paste it into Google Cloud Console → Credentials → OAuth Client → Authorized redirect URIs.

## RSS feed returns no articles
Check if feed URL opens in browser. Replace broken RSS URL.

## Email body shows HTML as plain text
Use `{{ $json.html }}` in the Gmail message field.

## Too many articles
In `Build Email Digest`, change:
```javascript
const MAX_ARTICLES = 10;
```

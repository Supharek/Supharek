# Amadeus

**Local-first AI assistant · Python, FastAPI, SQLite, WebSocket, TypeScript, Android**

I built a desktop and mobile assistant that lets the user approve actions and roll back changes using checkpoints. The backend stores state in SQLite and sends progress updates to connected clients over WebSocket.

## Debugging a delayed completion update

A background task could finish before the interface reported completion. I traced the delay to a race between the background task and the WebSocket bridge. I corrected the event ordering so the desktop and Android clients received the completion update as soon as the task finished.

## Verification

| Check | Recorded result |
| --- | ---: |
| Backend tests with Pytest | 12/12 passed |
| Mobile tests with Vitest | 29/29 passed |
| TypeScript check with `tsc --noEmit` | 0 errors |

The bug changed how I think about completion in a multi-device app. I need to check both when the backend finishes and when the person using the app sees the result.

[← All projects](https://github.com/Supharek#selected-projects)

# BANTR — Foundation Setup

> Social media comment management dashboard. Start a conversation.

---

## 1. OVERVIEW

Bantr is a self-hosted social media engagement dashboard. Phase 1 is Reddit-only: schedule posts, monitor incoming comments, reply from a unified inbox, and manage all Reddit communications from one UI. The architecture is designed to expand to additional platforms (X, LinkedIn, Bluesky, etc.) in later phases.

---

## 2. TECH STACK

| Component       | Technology                    | Why                                           |
|----------------|-------------------------------|-----------------------------------------------|
| Backend API    | Python 3.12 + FastAPI         | Async, clean, proven on ZEITBYTE_SERVER       |
| Reddit Engine  | PRAW (Python Reddit API Wrapper) | Battle-tested handling of OAuth, rate limits, comment trees |
| Frontend       | Next.js 15 (App Router)       | SSR + server actions, shadcn ecosystem        |
| UI Components  | shadcn/ui + TailwindCSS       | Fastest component library, copy-paste, no lock-in |
| Database       | SQLite (WAL mode)             | Zero-config, file-based, perfect for local tool |
| ORM            | SQLModel (SQLAlchemy wrapper) | Native FastAPI integration, type-safe         |
| Scheduler      | APScheduler                   | Python cron-like scheduling for post queue    |
| Deployment     | Docker Compose                | 3 containers: backend, frontend, cloudflared  |

---

## 3. ARCHITECTURE

```
                    bantr.zeitbyte.co
                          │
                   ┌──────┴──────┐
                   │ Cloudflared │
                   └──────┬──────┘
                          │
              ┌───────────┴───────────┐
              │                       │
      ┌───────┴────────┐     ┌────────┴────────┐
      │  Next.js (3000)│     │ FastAPI (8000)  │
      │  Frontend/UI   │     │  Backend/API    │
      │  shadcn/ui     │     │  PRAW engine    │
      └───────┬────────┘     │  APScheduler    │
              │              └────────┬────────┘
              │                       │
              └───────────┬───────────┘
                          │
                   ┌──────┴──────┐
                   │  SQLite DB  │
                   │  bantr.db   │
                   └─────────────┘
```

### Container Layout

| Container      | Image           | Port  | Purpose                          |
|---------------|-----------------|-------|----------------------------------|
| bantr-backend | Python/FastAPI  | 8000  | Reddit API proxy, scheduler, DB  |
| bantr-frontend| Node/Next.js    | 3000  | Dashboard UI                     |
| bantr-tunnel  | cloudflared     | -     | Public access via CF tunnel      |

### Request Flow
- Frontend calls FastAPI for all Reddit operations (list comments, reply, schedule post)
- FastAPI uses PRAW to interact with Reddit's API
- SQLite stores account tokens, post schedules, reply history, settings
- APScheduler runs inside FastAPI process, checks for due scheduled posts

---

## 4. DATA MODELS

### `reddit_account`
Stores OAuth credentials for connected Reddit accounts.

| Field           | Type    | Notes                                    |
|----------------|---------|------------------------------------------|
| id             | int PK  | Auto-increment                           |
| username       | str     | Reddit u/ name                           |
| client_id      | str     | Reddit app client_id                     |
| client_secret  | str     | Reddit app client_secret                 |
| refresh_token  | str     | OAuth refresh token                      |
| access_token   | str     | Current access token (expires ~1hr)      |
| token_expires  | datetime| When access_token expires                |
| user_agent     | str     | Unique UA string for API compliance      |
| is_active      | bool    | Enable/disable account                   |
| created_at     | datetime|                                          |

### `scheduled_post`
Posts queued for future publishing.

| Field           | Type    | Notes                                    |
|----------------|---------|------------------------------------------|
| id             | int PK  | Auto-increment                           |
| account_id     | FK      | → reddit_account.id                      |
| subreddit      | str     | Target subreddit (without r/)            |
| title          | str     | Post title                               |
| body           | text    | Post body (markdown)                     |
| flair_id       | str     | Optional flair                           |
| is_self        | bool    | Text post (true) vs link post (false)    |
| link_url       | str     | For link posts                           |
| scheduled_for  | datetime| When to publish                          |
| status         | str     | draft / queued / publishing / posted / failed |
| reddit_post_id | str     | Reddit thing_id after posting (t3_xxxx)  |
| posted_at      | datetime| Actual publish time                      |
| error_message  | str     | If failed                                |
| created_at     | datetime|                                          |

### `tracked_post`
Posts we're monitoring for incoming comments.

| Field           | Type    | Notes                                    |
|----------------|---------|------------------------------------------|
| id             | int PK  | Auto-increment                           |
| account_id     | FK      | → reddit_account.id                      |
| reddit_post_id | str     | t3_xxxx                                  |
| subreddit      | str     | Source subreddit                         |
| title          | str     | Cached post title                        |
| author         | str     | u/ poster (may not be us)                |
| last_checked   | datetime| Last comment fetch                       |
| comment_count  | int     | Last known comment count                 |
| is_tracking    | bool    | Active tracking on/off                   |
| created_at     | datetime|                                          |

### `comment`
Incoming comments on tracked posts (cached for inbox view).

| Field            | Type    | Notes                                   |
|-----------------|---------|-----------------------------------------|
| id              | int PK  | Auto-increment                          |
| tracked_post_id | FK      | → tracked_post.id                       |
| reddit_comment_id| str    | t1_xxxx                                 |
| parent_id       | str     | t1_xxxx (parent comment) or t3_xxxx (post) |
| author          | str     | u/ commenter                            |
| body            | text    | Comment markdown                        |
| score           | int     | Upvotes - downvotes                     |
| is_reply        | bool    | Has Bantr already replied?              |
| reply_id        | str     | t1_xxxx of our reply (if replied)       |
| reply_body      | text    | What we replied                         |
| replied_at      | datetime|                                         |
| is_read         | bool    | Inbox read/unread state                 |
| is_starred      | bool    | User flagged                            |
| created_at      | datetime| Comment creation time (from Reddit)     |
| fetched_at      | datetime| When we pulled it                       |

### `bantr_user`
Dashboard authentication (who can access Bantr itself).

| Field           | Type    | Notes                                    |
|----------------|---------|------------------------------------------|
| id             | int PK  | Auto-increment                           |
| username       | str     | Dashboard login                          |
| password_hash  | str     | bcrypt hash                              |
| display_name   | str     |                                          |
| is_admin       | bool    |                                          |
| created_at     | datetime|                                          |

### `setting`
Key-value store for app configuration.

| Field  | Type | Notes           |
|--------|------|-----------------|
| key    | str  | Unique          |
| value  | str  | JSON-serialized |

---

## 5. API ENDPOINTS

### Auth
| Method | Path                      | Description                     |
|--------|---------------------------|---------------------------------|
| POST   | /api/auth/login           | Dashboard login (JWT)           |
| POST   | /api/auth/logout          | Clear session                   |
| GET    | /api/auth/me              | Current user                    |

### Reddit Accounts
| Method | Path                              | Description                     |
|--------|-----------------------------------|---------------------------------|
| GET    | /api/accounts                     | List connected accounts         |
| POST   | /api/accounts                     | Add Reddit account (OAuth flow) |
| DELETE | /api/accounts/{id}                | Disconnect account              |
| GET    | /api/accounts/{id}/validate       | Check if token is valid         |

### Posts (Scheduling)
| Method | Path                              | Description                     |
|--------|-----------------------------------|---------------------------------|
| GET    | /api/posts                        | List scheduled posts            |
| POST   | /api/posts                        | Create scheduled post           |
| PUT    | /api/posts/{id}                   | Update scheduled post           |
| DELETE | /api/posts/{id}                   | Delete scheduled post           |
| POST   | /api/posts/{id}/publish-now       | Publish immediately             |

### Inbox (Comments)
| Method | Path                              | Description                     |
|--------|-----------------------------------|---------------------------------|
| GET    | /api/inbox                        | List comments (filter/sort/paginate) |
| GET    | /api/inbox/{id}/thread            | Get comment thread tree         |
| POST   | /api/inbox/{id}/reply             | Reply to comment                |
| PUT    | /api/inbox/{id}/read              | Mark read/unread                |
| PUT    | /api/inbox/{id}/star              | Star/unstar                     |
| POST   | /api/inbox/refresh                | Force pull new comments         |

### Tracked Posts
| Method | Path                              | Description                     |
|--------|-----------------------------------|---------------------------------|
| GET    | /api/tracked                      | List tracked posts              |
| POST   | /api/tracked                      | Add post to track (by URL/id)   |
| DELETE | /api/tracked/{id}                 | Stop tracking                   |
| POST   | /api/tracked/{id}/check           | Force comment check now         |

### Subreddit Helpers
| Method | Path                              | Description                     |
|--------|-----------------------------------|---------------------------------|
| GET    | /api/subreddits/search            | Search subreddits               |
| GET    | /api/subreddits/{name}/flairs     | Get available post flairs       |
| GET    | /api/subreddits/{name}/rules      | Get subreddit rules             |

---

## 6. KEY WORKFLOWS

### Reddit OAuth Flow
1. User adds account in Bantr UI
2. Bantr redirects to Reddit authorize URL (PRAW's `reddit.auth.url()`)
3. Reddit redirects back with `code` param
4. Backend exchanges code for access_token + refresh_token (PRAW's `reddit.auth.authorize()`)
5. Tokens stored in SQLite
6. Backend refreshes access_token automatically when expired (PRAW handles this)

### Comment Inbox Pipeline
1. APScheduler runs every 5 minutes
2. For each tracked_post, fetch new comments via PRAW (`submission.comments.list()`)
3. Diff against stored comments — insert new ones into `comment` table
4. Frontend polls `/api/inbox` (or SSE push) to show new comments
5. User reads, stars, or replies from the UI
6. Reply is posted via PRAW (`comment.reply()`) and linked to the original

### Scheduled Post Pipeline
1. User creates a post, picks datetime, saves as `status=draft`
2. User confirms → `status=queued`
3. APScheduler checks every minute for posts where `scheduled_for <= now AND status=queued`
4. Sets `status=publishing`, calls PRAW (`reddit.submit()`)
5. On success: stores `reddit_post_id`, auto-adds to `tracked_post`, sets `status=posted`
6. On failure: stores error, sets `status=failed`, retries 3x with backoff

### Token Refresh
1. Before any API call, check if `access_token` is expired
2. If expired, call PRAW's refresh mechanism
3. Store new `access_token` and `token_expires` in SQLite
4. If refresh fails, mark account as `is_active=false` and alert the UI

---

## 7. FRONTEND PAGES

| Page                   | Route                  | Description                            |
|-----------------------|------------------------|----------------------------------------|
| Login                 | /login                 | Dashboard auth                         |
| Dashboard (home)      | /                      | Overview: unread count, scheduled, stats |
| Inbox                 | /inbox                 | Unified comment inbox (shadcn data table) |
| Inbox Thread View     | /inbox/[id]           | Full comment thread with reply box     |
| Schedule Post         | /schedule              | Compose + schedule a Reddit post       |
| Scheduled Posts       | /schedule/list         | Manage queued/draft/posted posts       |
| Tracked Posts         | /tracked               | Posts being monitored for comments     |
| Accounts              | /accounts              | Manage connected Reddit accounts       |
| Settings              | /settings              | Bantr config, polling interval, etc.   |

### shadcn/ui Components to Use
- `data-table` — Inbox comment list with filtering/sorting/pagination
- `command` — Quick search / navigation palette
- `dialog` — Reply composer modal
- `form` + `textarea` — Post composer and reply editor
- `calendar` + `popover` — Date/time picker for scheduling
- `badge` — Status indicators (unread, replied, queued)
- `avatar` — Reddit user avatars
- `tabs` — Switch between inbox/scheduled/tracked views
- `toast` — Notifications (reply sent, post published, errors)
- `sidebar` — Left nav layout
- `card` — Dashboard stat cards

---

## 8. DOCKER COMPOSE LAYOUT

```
bantr/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py              # FastAPI app entry
│   ├── config.py            # Settings/env
│   ├── database.py          # SQLite + SQLModel setup
│   ├── models.py            # All data models
│   ├── auth.py              # JWT dashboard auth
│   ├── scheduler.py         # APScheduler setup
│   ├── reddit/
│   │   ├── client.py        # PRAW client factory + token management
│   │   ├── posts.py         # Post scheduling logic
│   │   ├── comments.py      # Comment fetching + reply logic
│   │   └── oauth.py         # Reddit OAuth flow handlers
│   └── routes/
│       ├── auth.py
│       ├── accounts.py
│       ├── posts.py
│       ├── inbox.py
│       ├── tracked.py
│       └── subreddits.py
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── components.json      # shadcn config
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx          # Dashboard
│   │   │   ├── inbox/
│   │   │   ├── schedule/
│   │   │   ├── tracked/
│   │   │   ├── accounts/
│   │   │   └── settings/
│   │   ├── components/
│   │   │   ├── ui/               # shadcn components
│   │   │   └── bantr/            # Custom components
│   │   └── lib/
│   │       ├── api.ts            # API client
│   │       └── types.ts          # TypeScript types
│   └── public/
├── cloudflared/
│   └── (credentials mounted from WSL path)
└── docs/
    └── foundation_setup.md  # This file
```

---

## 9. ENVIRONMENT VARIABLES

### Backend (.env)
```
# Bantr Dashboard
JWT_SECRET=              # Random secret for dashboard auth
BANTR_ADMIN_USER=        # Initial admin username
BANTR_ADMIN_PASS=        # Initial admin password

# Database
DATABASE_URL=sqlite:///data/bantr.db

# Reddit OAuth (per-account, but default app for first connect)
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_REDIRECT_URI=http://localhost:8000/api/accounts/callback

# Scheduler
COMMENT_POLL_INTERVAL_MINUTES=5
POST_CHECK_INTERVAL_MINUTES=1

# CORS
FRONTEND_URL=http://localhost:3000
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## 10. BLOCKERS & RISKS

### Critical Blockers (must solve before MVP works)

**B1. Reddit OAuth App Registration**
- Need to create a "script" or "web app" at https://www.reddit.com/prefs/apps
- Requires a Reddit account (Sam's)
- Must set exact redirect URI
- **Impact:** Nothing works without this
- **Mitigation:** Create the app first, store client_id/secret in Infisical

**B2. Reddit API Rate Limits**
- OAuth: 60 requests/minute per account
- Fetching comment trees for many posts can burn through this fast
- **Impact:** Comment polling could hit limits with 10+ tracked posts
- **Mitigation:** Batch polling, stagger checks, cache aggressively, only fetch new comments since last_check using `?limit=N&after=`

**B3. Reddit API Pricing / Tier Changes**
- Reddit introduced paid API tiers in 2023
- Free tier still available for personal/non-commercial scripts but has limits
- **Impact:** Could hit usage caps if monitoring many subreddits
- **Mitigation:** Stay within free tier limits for now; document the quotas

**B4. Comment Tree Complexity**
- Reddit returns nested objects with "kind": "more" (load more comments) and "kind": "t1" (actual comments)
- PRAW's `submission.comments.replace_more()` can be slow and API-expensive
- **Impact:** Fetching complete threads may timeout or burn rate limit
- **Mitigation:** Only fetch top-level + first reply depth for inbox; lazy-load deeper threads on demand

**B5. Token Refresh Reliability**
- Access tokens expire after 1 hour
- Refresh tokens can be revoked by Reddit (password change, app changes)
- **Impact:** Account goes offline silently, scheduled posts fail
- **Mitigation:** Background token health check every 15 min, surface dead accounts in UI immediately

### Technical Blockers (solve during development)

**B6. SQLite Concurrency**
- WAL mode allows concurrent reads + 1 writer
- If scheduler writes while frontend reads, could get "database is locked"
- **Impact:** Rare write contention errors
- **Mitigation:** Enable WAL mode, set busy_timeout=5000, use connection pooling, retry on lock

**B7. CORS Between Next.js and FastAPI**
- Next.js runs on :3000, FastAPI on :8000 — different origins
- **Impact:** Browser blocks API calls
- **Mitigation:** Configure CORSMiddleware in FastAPI with FRONTEND_URL, or use Next.js rewrites to proxy

**B8. Scheduled Posts When Container Is Down**
- If backend restarts, scheduled posts in the past are missed
- **Impact:** Posts silently never publish
- **Mitigation:** On startup, check for overdue `status=queued` posts and publish them with a "delayed" flag

**B9. Reddit Markdown vs Display**
- Reddit uses a specific markdown flavor (not pure CommonMark)
- **Impact:** Formatting looks different in Bantr vs Reddit
- **Mitigation:** Use a Reddit-compatible markdown renderer (snudown-compatible)

**B10. Multi-Subreddit Post Rules**
- Each subreddit has its own rules, flair requirements, title formatting
- **Impact:** Scheduled posts get rejected by subreddit automoderator
- **Mitigation:** Fetch and display subreddit rules before posting; validate title length, flair requirements

### UX / Product Risks

**B11. Real-Time Feel Without WebSockets**
- Polling every 5 min feels slow for an "inbox"
- **Impact:** Users miss timely engagement opportunities
- **Mitigation:** Phase 1 uses polling + manual refresh button. Phase 2 adds SSE (Server-Sent Events) for push notifications

**B12. Reply Context Loss**
- Replying from a flat inbox loses thread context
- **Impact:** Users don't know what they're replying to
- **Mitigation:** Thread view page that shows the full comment chain above the reply box

**B13. Rate Limit Visibility**
- Users need to know when they're approaching API limits
- **Impact:** Operations fail silently
- **Mitigation:** Backend tracks API calls per account, exposes remaining quota in UI header

---

## 11. REDDIT API REFERENCE

### PRAW Key Methods
```python
# Auth
reddit = praw.Reddit(
    client_id="...",
    client_secret="...",
    refresh_token="...",
    user_agent="bantr/1.0 by /u/username"
)

# Submit post
submission = reddit.subreddit("name").submit(
    title="...", selftext="...", flair_id="..."
)

# Get post comments
submission = reddit.submission(id="POST_ID")
submission.comments.replace_more(limit=0)  # Skip "load more"
for comment in submission.comments.list():
    print(comment.author, comment.body, comment.score)

# Reply to comment
comment = reddit.comment(id="T1_ID")
comment.reply("Response text")

# Reply to post (top-level)
submission.reply("Top-level comment")

# Token refresh (PRAW handles automatically)
# But we can check:
print(reddit.auth.scopes())  # Check current scopes
```

### Reddit API Endpoints Used
| Endpoint                              | Method | Purpose                    |
|--------------------------------------|--------|----------------------------|
| /api/v1/access_token                  | POST   | OAuth token exchange       |
| /api/v1/me                            | GET    | Verify account             |
| /r/{sub}/api/selectflair              | GET    | Available flairs           |
| /r/{sub}/about/rules                  | GET    | Subreddit rules            |
| /api/submit                           | POST   | Submit post                |
| /comments/{post_id}                   | GET    | Fetch post + comments      |
| /api/comment                          | POST   | Reply to comment/post      |

---

## 12. SECURITY CONSIDERATIONS

- Dashboard auth: JWT-based login (bcrypt password hashing)
- Reddit tokens stored in SQLite (consider encryption at rest with SQLCipher if needed later)
- CORS locked to frontend URL
- Cloudflared tunnel provides HTTPS termination
- No Reddit credentials ever exposed to frontend — all Reddit calls go through FastAPI backend
- User agent string must be unique and descriptive per Reddit API TOS
- Rate limiting must respect Reddit's 60 req/min guideline

---

## 13. BUILD ORDER (Phased Approach)

### Phase 1: Foundation (MVP)
1. Docker Compose skeleton + Dockerfiles
2. FastAPI app with SQLite + SQLModel models
3. Dashboard auth (login page)
4. Reddit OAuth flow (connect account)
5. Scheduled post creation + scheduler
6. Comment fetching for tracked posts
7. Inbox UI (shadcn data table)
8. Reply from inbox
9. Cloudflare tunnel setup

### Phase 2: Polish
10. Real-time updates (SSE)
11. Comment threading view
12. Subreddit rules + flair validation
13. Rate limit dashboard
14. Dark mode
15. Mobile responsive

### Phase 3: Expand
16. Add X/Twitter integration
17. Add LinkedIn integration
18. Add Bluesky integration
19. Unified inbox across all platforms
20. AI-powered reply suggestions

---

## 14. CLOUDFLARE TUNNEL

Subdomain: bantr.zeitbyte.co
Tunnel: Existing cloudflared or new dedicated container
Config: Route to frontend on :3000, API proxy on :8000/api

---

## 15. INFISICAL SECRETS

Store in Infisical project `bantr`, environment `dev`:
- REDDIT_CLIENT_ID
- REDDIT_CLIENT_SECRET
- JWT_SECRET
- BANTR_ADMIN_USER
- BANTR_ADMIN_PASS

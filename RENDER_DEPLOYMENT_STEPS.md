# 🚀 Complete Render Deployment Guide - Visual Steps

## Before You Start
- ✅ Code is pushed to GitHub
- ✅ You have a GitHub account
- ✅ Render can access your GitHub repo

---

## Step 1: Sign In to Render

**Go to:** https://render.com

**Click:** "Sign In" button (top right)

```
┌─────────────────────────────────┐
│ Render Home Page                │
│ [Sign In]  [Get Started]        │  ← Click "Sign In"
└─────────────────────────────────┘
```

**Option 1:** Sign in with GitHub
- Click "Continue with GitHub"
- Authorize Render to access your repos
- You'll be redirected to Render dashboard

**Option 2:** Email/Password
- Enter your email and password
- Click "Sign In"

---

## Step 2: Create New Web Service

After signing in, you'll see your **Render Dashboard**.

**What you'll see:**
```
┌────────────────────────────────────┐
│ Dashboard                          │
│                                    │
│  [New +] ← CLICK THIS             │
│                                    │
│  Services: (empty)                 │
└────────────────────────────────────┘
```

**Click:** `[New +]` button (top left)

---

## Step 3: Select "Web Service"

A dropdown menu appears:

```
┌──────────────────────┐
│ New +               │
├──────────────────────┤
│ Web Service         │  ← SELECT THIS
│ Static Site         │
│ PostgreSQL          │
│ Redis               │
│ Background Worker   │
└──────────────────────┘
```

**Click:** "Web Service"

---

## Step 4: Connect Your GitHub Repository

**New page appears:**

```
┌────────────────────────────────────┐
│ Connect a Repository               │
│                                    │
│ Select a repository:               │
│ ┌──────────────────────────────┐  │
│ │ zoom-clone-with-webrtc  ✓    │  │
│ │ other-repo                   │  │
│ │ another-repo                 │  │
│ └──────────────────────────────┘  │
│                                    │
│              [Connect] ← CLICK     │
└────────────────────────────────────┘
```

**Find and select:** `Zoom-Clone-With-WebRTC` repository

**Click:** `[Connect]` button

---

## Step 5: Configure Deployment Settings

**IMPORTANT:** This page has multiple sections. Fill them in order:

### Section A: Service Name
```
Name: zoom-clone-signaling
      └─ Can be any name (this appears in your URL)
```

### Section B: Branch
```
Branch: main
        └─ Should auto-fill; make sure it says "main"
```

### Section C: Build Command
```
Build Command: npm install
               └─ PASTE THIS EXACTLY
```

### Section D: Start Command
```
Start Command: node server.js
               └─ PASTE THIS EXACTLY
```

### Section E: Environment
```
Environment: Node
             └─ Should be pre-selected
```

### Section F: Instance Type
```
Free  ← SELECT THIS (for testing)
```

---

## Step 6: Complete Form Example

Your form should look like this:

```
┌──────────────────────────────────────────┐
│ Create Web Service                       │
├──────────────────────────────────────────┤
│ Name: [zoom-clone-signaling          ] │
│ Branch: [main                        ] │
│                                        │
│ Build Command:                         │
│ [npm install                         ] │
│                                        │
│ Start Command:                         │
│ [node server.js                      ] │
│                                        │
│ Environment: [Node  ▼]                │
│                                        │
│ Instance Type: ◉ Free  ○ Pro         │
│                                        │
│ [Create Web Service] ← CLICK THIS     │
└──────────────────────────────────────────┘
```

**Click:** `[Create Web Service]` button at bottom

---

## Step 7: Deployment In Progress

After clicking "Create Web Service", you'll see:

```
┌──────────────────────────────────────┐
│ Building...                          │
│                                      │
│ ⏳ Preparing build environment       │
│ ⏳ Installing dependencies           │
│ ⏳ Running build command              │
│                                      │
│ (Wait 2-3 minutes)                  │
└──────────────────────────────────────┘
```

**You'll see a log showing:**
- `npm install` running
- Dependencies installing
- `node server.js` starting

When complete, the log will show:
```
> node server.js

Signaling server listening on port 3000
```

---

## Step 8: Find Your Deployed URL ⭐ THIS IS YOUR ANSWER

Once deployment finishes (green checkmark ✅), your dashboard shows:

```
┌──────────────────────────────────────────────┐
│ ✅ LIVE                                       │
│                                              │
│ zoom-clone-signaling                         │
│                                              │
│ https://server-port-1-u9hs.onrender.com    │
│ └─ COPY THIS URL                             │
│                                              │
│ Last deployed: Just now                      │
│ Status: Live                                 │
│                                              │
│ [Open]  [Logs]  [Settings]                  │
└──────────────────────────────────────────────┘
```

**YOUR DEPLOYED URL IS:** 
```
https://server-port-1-u9hs.onrender.com
```

(Your actual URL might be slightly different, but follow same pattern)

---

## Step 9: Verify Deployment Works

**Click:** `[Open]` button (or paste URL in browser)

You should see:
- The web interface loads
- NO errors in the address bar
- A "Welcome" or room selection page appears

**Check Logs:**
Click `[Logs]` to see real-time server output:
```
Signaling server listening on port 3000
Connected clients: 0
```

---

## 📋 Quick Reference: Where to Find What

| What You Need | Where to Find It |
|---------------|-----------------|
| Service Name | Dashboard, top of card |
| Deployed URL | Dashboard, middle of card (blue link) |
| Logs | Click `[Logs]` button on dashboard |
| Settings | Click `[Settings]` button on dashboard |
| Status | Green ✅ = Live, Red ❌ = Error |

---

## 🔧 Your Deployed URL for Next Steps

Once you see the green ✅ status with URL like:
```
https://server-port-1-u9hs.onrender.com
```

**Copy this URL and use it in:**

### Android App Update:
```kotlin
// SignalingConfig.kt
const val DEFAULT_SERVER_URL = "https://server-port-1-u9hs.onrender.com"
```

### Streamlit Update:
```python
# streamlit_app.py
DEPLOYED_SERVER_URL = "https://server-port-1-u9hs.onrender.com"
```

---

## ❌ Common Issues

### Issue: Deployment fails with "Build error"
- **Check:** `npm install` can run
- **Solution:** Run locally: `npm install` in your terminal
- **File:** Verify package.json is valid

### Issue: Status shows "Crashed"
- **Check:** Server log for errors (click [Logs])
- **Solution:** Ensure server.js runs: `node server.js` locally
- **File:** Check server.js has correct PORT configuration

### Issue: Can't see deployment URL
- **Solution:** Wait for build to complete (green checkmark)
- **Scroll:** URL might be below the fold
- **Click:** "Open" button to test

### Issue: "https://server-port-1-u9hs.onrender.com" shows 404
- **Wait:** Free tier might sleep after 15 mins inactivity
- **Solution:** Refresh page (it will wake up in 30 seconds)
- **Check:** Logs to confirm server started

---

## ✅ Success Checklist

- [ ] Render account created
- [ ] Repository connected to Render
- [ ] Service name entered: `zoom-clone-signaling`
- [ ] Build command: `npm install`
- [ ] Start command: `node server.js`
- [ ] Instance type: `Free`
- [ ] Web Service created (green checkmark ✅)
- [ ] Deployed URL copied (e.g., `https://server-port-1-u9hs.onrender.com`)
- [ ] Clicked `[Open]` and saw app load
- [ ] Logged show: `Signaling server listening on port 3000`

---

**Once all checked ✅, you're ready for Step 4 (update Android app + Streamlit)!**

Questions? Check Render dashboard [Logs] tab for detailed error messages.

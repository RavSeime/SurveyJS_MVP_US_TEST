# SurveyJS AI Interview - Deployment Guide

This is a **SurveyJS-based migration** from Qualtrics that hosts your AI interview chat interface. It connects to your existing backend at `https://qual-int-mvp.onrender.com/` without requiring any backend changes except CORS permissions.

## 📁 Repository Structure

```
SurveyJS_MVP/
├── index.html       # Main SurveyJS chat interface
├── render.yaml      # Render deployment configuration
└── README.md        # This file
```

## 🔑 Embedded Data Fields (Matching Qualtrics)

The survey uses these hidden fields (just like your Qualtrics setup):

| Field | Description | Default Value | Source |
|-------|-------------|---------------|--------|
| `interview_id` | Interview type identifier | `BAKER_BRUN` | URL param or default |
| `interview_endpoint` | Backend API URL | `https://qual-int-mvp.onrender.com/` | URL param or default |
| `user_id` | Unique session identifier | `U_<timestamp>` | URL param or auto-generated |
| `first_question` | First question from server | *(set by backend)* | Stored after first API call |

## 🌐 URL Parameters

You can override defaults using URL parameters (just like Qualtrics distribution links):

```
https://your-site.onrender.com/?interview_id=BAKER_BRUN&endpoint=https://qual-int-mvp.onrender.com/&user_id=U_12345
```

### Examples:

**Default (no params):**
```
https://your-site.onrender.com/
```

**Custom interview:**
```
https://your-site.onrender.com/?interview_id=CUSTOM_INTERVIEW&user_id=U_participant_001
```

**Different backend:**
```
https://your-site.onrender.com/?endpoint=https://your-backend.com/&interview_id=TEST
```

## 🚀 Deploy to Render

### Step 1: Push to GitHub

```bash
git add .
git commit -m "SurveyJS migration from Qualtrics"
git push
```

### Step 2: Create Static Site on Render

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click **"New +"** → **"Static Site"**
3. Connect your GitHub repository
4. Render will auto-detect `render.yaml`
5. Click **"Create Static Site"**

### Step 3: Update Backend CORS

Add your Render site URL to your backend's CORS allowed origins:

```python
# Example for Flask/Python backend
CORS(app, origins=[
    "https://your-site.onrender.com",
    "http://localhost:*"  # for local testing
])
```

```javascript
// Example for Express/Node backend
app.use(cors({
  origin: [
    "https://your-site.onrender.com",
    /^http:\/\/localhost/  // for local testing
  ]
}));
```

## 🧪 Test Locally

### Option 1: Open directly
- Double-click `index.html` or drag it into your browser
- Add URL params: `file:///path/to/index.html?interview_id=TEST&user_id=U_local`

### Option 2: Local server (recommended)
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

Then visit:
```
http://localhost:8000/?interview_id=BAKER_BRUN&user_id=U_test
```

## ✅ Features (Ported from Qualtrics)

- ✅ **Dancing dots animation** while waiting for server response
- ✅ **Copy/paste prevention** in chat area and input field
- ✅ **Comprehensive error handling** with Norwegian/English messages
- ✅ **---END--- detection** to mark interview completion
- ✅ **Embedded data fields** matching Qualtrics setup
- ✅ **URL parameter support** for distribution
- ✅ **Norwegian UI text** ("Skriv svarer ditt her...", "Send svar", etc.)
- ✅ **Identical styling** to your Qualtrics HTML

## 🔧 Backend API Requirements

Your backend must accept:

**Endpoint:** `POST {endpoint}/next`

**Request:**
```json
{
  "user_message": "User's response text",
  "session_id": "U_12345",
  "interview_id": "BAKER_BRUN"
}
```

**Response:**
```json
{
  "message": "Next question from AI\n\n---END--- (optional marker for last message)"
}
```

## 📊 Differences from Qualtrics

| Feature | Qualtrics | SurveyJS |
|---------|-----------|----------|
| Library | jQuery + Qualtrics API | Native fetch + SurveyJS |
| Data storage | Qualtrics survey flow | SurveyJS survey data |
| Distribution | Qualtrics panels | URL params |
| Hosting | Qualtrics servers | Your Render static site |
| Cost | $$$ per response | Free (static hosting) |

## 🆘 Troubleshooting

### Blank page locally?
- Check browser console for errors
- Try another browser (Chrome/Edge/Firefox)
- Use local server instead of file://

### CORS errors?
- Make sure your backend allows your Render domain
- Check Network tab in DevTools for failed requests

### Dancing dots don't disappear?
- Backend didn't respond or returned invalid JSON
- Check console for fetch errors

### "Intervju avsluttet" button appears too early?
- Your backend message contains `---END---` marker
- This is intentional to signal interview completion

## 📝 Customization

### Change default endpoint:
Edit line 48 in `index.html`:
```javascript
defaultValue: getUrlParam("endpoint", "https://YOUR-NEW-BACKEND.com/")
```

### Change default interview_id:
Edit line 43 in `index.html`:
```javascript
defaultValue: getUrlParam("interview_id", "YOUR_DEFAULT_ID")
```

### Modify styling:
The chat UI HTML is on lines 63-73. You can adjust colors, sizes, borders inline or add a `<style>` section.

## 🎯 Migration Checklist

- [x] SurveyJS replaces Qualtrics survey engine
- [x] Embedded data fields match Qualtrics
- [x] Dancing dots animation works
- [x] Copy/paste prevention active
- [x] Error handling with detailed messages
- [x] ---END--- marker detection
- [x] Norwegian UI text preserved
- [x] URL parameters for distribution
- [x] Ready for Render deployment

## 📞 Support

If you encounter issues:
1. Check browser console for errors
2. Verify backend CORS settings
3. Test with simple curl:
   ```bash
   curl -X POST https://qual-int-mvp.onrender.com/next \
     -H "Content-Type: application/json" \
     -d '{"user_message":"","session_id":"U_test","interview_id":"BAKER_BRUN"}'
   ```

---

**Your backend remains unchanged!** Just add CORS permissions for your new Render URL.

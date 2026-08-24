# 🚀 Deployment Guide

This guide describes how to deploy the Travel Explorer frontend to **Vercel** with full client-side routing support.

---

## ⚡ Deployment to Vercel

### 1. Connect GitHub Repository
1. Log in to [Vercel](https://vercel.com).
2. Click **Add New Project** and import `Nivedreddy6/Travel-`.
3. Select the Framework Preset as **Vite**.

### 2. Build & Output Settings
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

### 3. SPA Routing Configuration (`vercel.json`)
To prevent `404 Not Found` errors when refreshing routes like `/destinations` or `/favorites`, ensure `vercel.json` exists in the repository root:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 🔄 Production Mock API
By default, in production build mode, `src/services/api.js` connects to:
```
https://my-json-server.typicode.com/Nivedreddy6/Travel-
```
This is automatically powered by your GitHub repository's `db.json` file.

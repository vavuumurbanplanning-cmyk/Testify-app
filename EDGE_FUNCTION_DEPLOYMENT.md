# 🚀 Edge Function Deployment Guide

## The "Failed to fetch" Error - Root Cause

The errors you're seeing:
```
❌ Error fetching profile: TypeError: Failed to fetch
❌ Error fetching testimonies: TypeError: Failed to fetch
```

These occur because the **Supabase Edge Function is not deployed yet**. The frontend is trying to call the API, but there's nothing listening.

---

## 🔧 Deploy the Edge Function - 3 Methods

### Method 1: Deploy via Supabase CLI (Recommended)

#### Step 1: Install Supabase CLI

**Mac/Linux:**
```bash
brew install supabase/tap/supabase
```

**Windows:**
```bash
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

**Or using npm:**
```bash
npm install -g supabase
```

#### Step 2: Login to Supabase
```bash
supabase login
```
This will open a browser window. Authorize the CLI.

#### Step 3: Link Your Project
```bash
supabase link --project-ref vshbsvsbvroqqyeumjdi
```

#### Step 4: Deploy the Function
```bash
supabase functions deploy server
```

#### Step 5: Verify Deployment
```bash
supabase functions list
```

You should see:
```
┌────────┬───────────┬────────┬──────────────────────┐
│ NAME   │ STATUS    │ REGION │ UPDATED              │
├────────┼───────────┼────────┼──────────────────────┤
│ server │ DEPLOYED  │ us     │ 2026-02-10T...       │
└────────┴───────────┴────────┴──────────────────────┘
```

---

### Method 2: Deploy via Supabase Dashboard (Manual)

#### Step 1: Go to Functions Dashboard
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

#### Step 2: Create New Function
1. Click **"Create a new function"**
2. Name: `server`
3. Click **"Create function"**

#### Step 3: Copy Function Code
1. Open `/supabase/functions/server/index.tsx` from your project
2. Copy the ENTIRE contents
3. Paste into the Supabase function editor

#### Step 4: Copy KV Store Code
1. Click **"Add a new file"** in the function editor
2. Name it: `kv_store.tsx`
3. Open `/supabase/functions/server/kv_store.tsx` from your project
4. Copy and paste contents

#### Step 5: Deploy
1. Click **"Deploy function"**
2. Wait for deployment to complete
3. You should see "Successfully deployed"

---

### Method 3: Deploy via GitHub Integration (Automated)

#### Step 1: Connect GitHub to Supabase
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/integrations
2. Click **"Connect GitHub"**
3. Authorize Supabase

#### Step 2: Enable Auto-Deploy
1. Select your repository
2. Enable **"Auto-deploy functions"**
3. Set branch to `main` or `master`

#### Step 3: Trigger Deployment
```bash
git add .
git commit -m "Deploy edge function"
git push origin main
```

Supabase will automatically deploy when you push.

---

## ✅ Verify Deployment

### Test the Health Endpoint

**Using curl:**
```bash
curl https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

**Expected Response:**
```json
{"status":"ok"}
```

**If you get this, your function is deployed! ✅**

### Test in Browser
Open this URL in your browser:
```
https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

You should see:
```json
{"status":"ok"}
```

---

## 🔐 Set Environment Variables

The edge function needs these environment variables to work:

### In Supabase Dashboard

1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
2. Under **"Function secrets"**, add:

```
SUPABASE_URL=https://vshbsvsbvroqqyeumjdi.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

**Where to find Service Role Key:**
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api
2. Under **"Project API keys"**, find **"service_role"** (secret)
3. Click **"Reveal"** and copy the key

### Using CLI

```bash
supabase secrets set SUPABASE_URL=https://vshbsvsbvroqqyeumjdi.supabase.co
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

---

## 🧪 Test All Endpoints

Once deployed, test each endpoint:

### 1. Health Check ✅
```bash
curl https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

### 2. Profile (Requires Auth)
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/profile
```

### 3. Testimonies
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/testimonies
```

### 4. Campaigns
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/campaigns
```

### 5. Referrals
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/referrals
```

### 6. Progress
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/progress
```

---

## 🐛 Troubleshooting

### Error: "Function not found"
**Solution**: The function isn't deployed. Use Method 1 or 2 above.

### Error: "SUPABASE_URL is not defined"
**Solution**: Set environment variables (see section above).

### Error: "Failed to get user"
**Solution**: 
1. Check that you're sending a valid access token
2. Verify the Service Role Key is correct

### Error: "Database table doesn't exist"
**Solution**: Run the SQL setup script from `/SUPABASE_SQL_SETUP.md`

### Function deploys but returns 500
**Solution**: Check function logs:
```bash
supabase functions logs server
```

Or in dashboard:
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server/logs

---

## 📋 Deployment Checklist

- [ ] Supabase CLI installed
- [ ] Logged into Supabase CLI
- [ ] Project linked
- [ ] Edge function deployed
- [ ] Environment variables set
- [ ] Health endpoint returns `{"status":"ok"}`
- [ ] SQL setup script executed
- [ ] Test profile endpoint with real token
- [ ] Test testimonies endpoint
- [ ] All "Failed to fetch" errors resolved

---

## 🎯 Quick Deploy (Copy-Paste Commands)

If you have Supabase CLI installed:

```bash
# Login
supabase login

# Link project
supabase link --project-ref vshbsvsbvroqqyeumjdi

# Deploy function
supabase functions deploy server

# Set secrets (replace with your actual service role key)
supabase secrets set SUPABASE_URL=https://vshbsvsbvroqqyeumjdi.supabase.co
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here

# Test deployment
curl https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

---

## ✅ After Successful Deployment

Once deployed:

1. ✅ Refresh your Testify app
2. ✅ Sign in or sign up
3. ✅ All pages should load without "Failed to fetch" errors
4. ✅ Profile should load
5. ✅ Testimonies should load
6. ✅ Campaigns should load
7. ✅ Referrals should load

---

## 📞 Need Help?

### Check Function Logs
**Dashboard**: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server/logs

**CLI**:
```bash
supabase functions logs server --tail
```

### Check Function Status
**Dashboard**: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

Should show:
- Function name: `server`
- Status: **Deployed** (green)

### Verify Database
Run in SQL Editor:
```sql
SELECT COUNT(*) FROM kv_store_b013cccc;
```

Should return a number (even if 0).

---

**"Go ye into all the world, and preach the gospel to every creature."** - Mark 16:15

🚀 **Deploy your function and watch your app come to life!**

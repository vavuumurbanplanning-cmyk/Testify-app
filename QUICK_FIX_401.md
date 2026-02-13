# ⚡ QUICK FIX - 401 Error

## The Issue
You're getting **"Failed to load testimonies (Status: 401)"**

## Most Likely Cause
**The edge function either:**
1. ❌ Isn't deployed yet
2. ❌ Doesn't have environment variables set
3. ❌ Needs to be redeployed after adding variables

---

## 🎯 Quick Test (30 seconds)

### Test 1: Is the function deployed?
Open this URL in your browser:
```
https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

**What did you see?**

### ✅ If you see: `{"status":"ok"}`
Great! Function is deployed. Go to **Fix #2** below.

### ❌ If you see: 404 or error
Function not deployed. Go to **Fix #1** below.

---

## Fix #1: Deploy the Function

The edge function probably isn't deployed yet. Here's how:

### Option A: Already have the code?
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions
2. Do you see a function named "server"?
   - **YES**: It exists, go to Fix #2
   - **NO**: Need to create it, follow Option B

### Option B: Deploy from scratch
**Use the file: FINAL_FIX_DEPLOY.md**

It has complete copy-paste instructions. Takes 5 minutes.

---

## Fix #2: Add Environment Variables

Even if the function is deployed, it needs these variables to work.

### Step 1: Get Your Service Role Key
1. Open: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api
2. Find the row that says **"service_role"** (has "secret" badge)
3. Click **"Reveal"** (eye icon)
4. Click **"Copy"** button
5. Keep this tab open!

### Step 2: Add the Secrets
1. Open new tab: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
2. Scroll to **"Edge Function secrets"** section
3. Click **"Add new secret"**

**First secret:**
- Name: `SUPABASE_URL`
- Value: `https://vshbsvsbvroqqyeumjdi.supabase.co`
- Click "Add" or "Save"

4. Click **"Add new secret"** again

**Second secret:**
- Name: `SUPABASE_SERVICE_ROLE_KEY`
- Value: [Paste the key you copied in Step 1]
- Click "Add" or "Save"

### Step 3: CRITICAL - Redeploy!
**This is the step most people forget!**

1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server
2. Click the blue **"Deploy"** button
3. Wait for "Successfully deployed" message

**Why?** Environment variables only take effect after redeployment!

### Step 4: Test Again
Open this URL:
```
https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/testimonies
```

**Should see**: `{"testimonies":[]}` (empty array is OK!)

**If you still see 401**: Go to Fix #3

---

## Fix #3: Check Function Logs

Let's see what the actual error is:

1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server
2. Click **"Logs"** tab
3. Open your Testify app in another tab
4. Try to load testimonies
5. Go back to Logs tab
6. Click **"Refresh"**
7. Look for error messages in red

**Common errors:**

### "SUPABASE_URL is not defined"
- Environment variables not set
- Go back to Fix #2, Step 2

### "Module not found"
- Wrong import path in code
- Make sure you used the code from FINAL_FIX_DEPLOY.md
- Line 5 should be: `import * as kv from "./kv_store";` (no .ts extension)

### "Table kv_store_b013cccc does not exist"
- Database table not created
- It should be auto-created by Figma Make
- Check: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/database/tables
- Look for table named "kv_store_b013cccc"

---

## Fix #4: User Authentication Issue

If the function works when you test the URL directly, but fails in the app:

### Check if User is Logged In
1. Open your Testify app
2. Look at the top right corner
3. Do you see your profile picture/name?
   - **YES**: You're logged in
   - **NO**: You need to log in

### Try Fresh Login
1. Sign out completely
2. Sign back in with Google or Facebook
3. Try loading testimonies again

---

## 🔍 Advanced Debugging

### Check the Actual Error
1. Open Testify app
2. Press **F12** (opens DevTools)
3. Go to **"Network"** tab
4. Reload the testimonies page
5. Find the request that says "testimonies"
6. Click on it
7. Look at the **"Response"** tab

**What does it say?**

- `{"error":"Unauthorized"}` → Auth token issue, try Fix #4
- `{"error":"Failed to get testimonies"}` → Database/KV issue, check logs
- Nothing/blank → CORS issue, function needs redeployment
- 404 → Function not deployed, go to Fix #1

---

## ✅ Success Checklist

Once you fix it, verify everything works:

1. [ ] Health endpoint returns `{"status":"ok"}`
2. [ ] Testimonies endpoint returns `{"testimonies":[...]}` (not 401)
3. [ ] App loads testimonies page without error
4. [ ] You can see the "Share Your Testimony" button
5. [ ] Creating a testimony works

---

## 🆘 Still Stuck?

**Before asking for help, provide these:**

1. **Health endpoint test result**:
   - What do you see at: https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health

2. **Testimonies endpoint test result**:
   - What do you see at: https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/testimonies

3. **Function exists?**:
   - Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions
   - Do you see "server" in the list? YES/NO

4. **Environment variables set?**:
   - Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
   - Do you see SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY? YES/NO

5. **Function logs**:
   - What errors show in the Logs tab?

---

## 🎯 Most Common Solution (Works 90% of Time)

**Do these 3 steps:**

1. Add environment variables (Fix #2)
2. Click Deploy button
3. Test the health URL

**That's it!** Should work after that! 🙏

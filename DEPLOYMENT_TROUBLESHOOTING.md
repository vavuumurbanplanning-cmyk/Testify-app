# 🔍 What's Your Error? Quick Solutions

## Find Your Error Below and Get Instant Solution

---

## 🚫 CLI Errors

### "command not found: supabase"
**Fix**: Install Supabase CLI
```bash
# Mac
brew install supabase/tap/supabase

# Windows
scoop install supabase

# Any OS
npm install -g supabase
```

### "failed to link project"
**Fix**: 
```bash
supabase logout
supabase login
supabase link --project-ref vshbsvsbvroqqyeumjdi
```

### "deployment failed"
**Fix**: Use manual deployment instead
👉 See: **MANUAL_DEPLOYMENT_GUIDE.md**

---

## 🌐 Browser/Dashboard Errors

### Can't find "Create function" button
**Check**: Are you at this URL?
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

### Deployment succeeds but health URL returns 404
**Fix**: 
1. Check function name is exactly: `server`
2. Wait 30 seconds and try again
3. Check function status shows "Deployed" (green)

### Health URL shows error page
**Fix**: 
1. Verify environment variables are set
2. Redeploy the function
3. Check function logs for specific error

---

## 🔐 Environment Variable Errors

### "SUPABASE_URL is not defined" in logs
**Fix**:
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
2. Add secret: `SUPABASE_URL` = `https://vshbsvsbvroqqyeumjdi.supabase.co`
3. **Redeploy function** (this is critical!)

### "SUPABASE_SERVICE_ROLE_KEY is not defined"
**Fix**:
1. Get key from: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api
2. Click "Reveal" on service_role key
3. Copy it
4. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
5. Add secret: `SUPABASE_SERVICE_ROLE_KEY` = [paste key]
6. **Redeploy function**

---

## 💾 Database Errors

### "Database table doesn't exist"
**Fix**: Run SQL setup script
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/sql
2. Open file: `SUPABASE_SQL_SETUP.md`
3. Copy the entire SQL script
4. Paste in SQL editor
5. Click "Run"

### "Failed to execute query"
**Fix**: Check if table exists
```sql
SELECT * FROM kv_store_b013cccc LIMIT 1;
```
If error, run setup script (see above)

---

## 🖥️ App Errors

### "Failed to fetch profile"
**Causes & Fixes**:

**1. Edge function not deployed**
- Test: https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
- Should return: `{"status":"ok"}`
- If 404: Deploy function (MANUAL_DEPLOYMENT_GUIDE.md)

**2. Environment variables missing**
- Check: Function logs show "SUPABASE_URL is not defined"
- Fix: Add environment variables and redeploy

**3. Database table missing**
- Check: SQL Editor → Run `SELECT * FROM kv_store_b013cccc`
- Fix: Run SQL setup script

### "Failed to fetch testimonies"
**Same fixes as "Failed to fetch profile" above**

### "Unauthorized" errors
**Fix**: 
1. Sign out and sign in again
2. Check Supabase Auth is enabled
3. Verify service role key is correct

---

## ⚡ Quick Decision Tree

**Start here**: What's happening?

### ❓ I can't deploy via CLI
→ Use manual deployment  
→ See: **MANUAL_DEPLOYMENT_GUIDE.md**

### ❓ Deployment succeeds but health URL fails
→ Check environment variables  
→ Redeploy after adding them

### ❓ Health URL works but app shows "Failed to fetch"
→ Run SQL setup script  
→ See: **SUPABASE_SQL_SETUP.md**

### ❓ Everything seems deployed but pages are empty
→ Sign up with new account  
→ Check browser console for specific errors

### ❓ I don't know what's wrong
→ Check function logs  
→ URL: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server  
→ Click "Logs" tab

---

## 📋 Deployment Verification Checklist

Go through this list in order:

### 1. Function Exists
- [ ] Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions
- [ ] See function named "server"
- [ ] Status shows "Deployed" (green)

### 2. Files Uploaded
- [ ] Click on function "server"
- [ ] Left sidebar shows: index.tsx
- [ ] Left sidebar shows: kv_store.tsx

### 3. Environment Variables Set
- [ ] Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
- [ ] See: SUPABASE_URL
- [ ] See: SUPABASE_SERVICE_ROLE_KEY

### 4. Function Redeployed After Variables
- [ ] After adding variables, clicked "Deploy" again
- [ ] Saw "Successfully deployed" message

### 5. Health Check Passes
- [ ] Open: https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
- [ ] See: {"status":"ok"}

### 6. Database Table Exists
- [ ] Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/editor
- [ ] See table: kv_store_b013cccc

### 7. App Works
- [ ] Open app, sign in
- [ ] No "Failed to fetch" errors in console
- [ ] All pages load

**If all checked ✅ → You're done!**  
**If any unchecked → Fix that step first**

---

## 🆘 Still Stuck?

### Check These in Order:

1. **Function Logs**
   - Go to function → Logs tab
   - Look for red error messages
   - Error message tells you exactly what's wrong

2. **Browser Console**
   - Open app
   - Press F12
   - Click Console tab
   - Look for red errors
   - Copy exact error message

3. **Network Tab**
   - Browser Console → Network tab
   - Try to load a page
   - Look for failed requests (red)
   - Click failed request
   - See response for error details

4. **Database**
   - Go to Table Editor
   - Check kv_store_b013cccc exists
   - Should have key and value columns

---

## 🎯 Most Common Issue: Forgot to Redeploy

**90% of issues are this**:

After adding environment variables, you MUST:
1. Go to function dashboard
2. Click "Deploy" button AGAIN
3. Wait for deployment
4. Then test

**Why?** The running function doesn't automatically see new variables. It needs to restart (redeploy) to load them.

---

## 📞 Copy This Template If You Need Help

```
I'm stuck at: [describe step]

What I did:
1. [step 1]
2. [step 2]
3. [step 3]

Error message I see:
[paste exact error]

What I've checked:
- [ ] Function deployed (green status)
- [ ] Environment variables set
- [ ] Redeployed after adding variables
- [ ] Health URL tested
- [ ] SQL script run
- [ ] Function logs checked

Logs show:
[paste any errors from logs]

Browser console shows:
[paste any errors from console]
```

---

## 🔧 Nuclear Option: Start Fresh

If nothing works, start completely fresh:

### Step 1: Delete Function
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions
2. Click on "server" function
3. Click "Delete function"
4. Confirm deletion

### Step 2: Follow Manual Guide
Start from Step 1 in **MANUAL_DEPLOYMENT_GUIDE.md**

### Step 3: Double-Check Each Step
- Don't skip any step
- Verify each step before moving to next
- Take your time

---

**"The Lord is my strength and my shield; my heart trusted in him, and I am helped."** - Psalm 28:7

💪 **You can do this! One step at a time.**

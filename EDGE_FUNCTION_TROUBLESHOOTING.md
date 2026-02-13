# 🔧 Edge Function Deployment Troubleshooting

## Tell Me Your Error

What error are you seeing? Match it below for the solution:

---

## Common Errors & Solutions

### Error: "supabase command not found"

**Problem**: Supabase CLI not installed

**Solution - Install CLI**:

**Mac:**
```bash
brew install supabase/tap/supabase
```

**Windows (PowerShell as Admin):**
```powershell
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

**Any OS (using npm):**
```bash
npm install -g supabase
```

**Verify installation:**
```bash
supabase --version
```

---

### Error: "Failed to link project"

**Problem**: Not logged in or wrong project ID

**Solution**:
```bash
# Login first
supabase login

# Then link with correct project ID
supabase link --project-ref vshbsvsbvroqqyeumjdi
```

If still fails, try:
```bash
# Use the password method
supabase link --password YOUR_DATABASE_PASSWORD
```

**Find your database password**:
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/database
2. Look for "Database password" 
3. If you don't have it, click "Reset database password"

---

### Error: "Failed to deploy function"

**Possible causes**:
1. Function has syntax errors
2. Missing dependencies
3. Wrong file structure

**Solution - Check file structure**:
```
/supabase
  /functions
    /server
      index.tsx
      kv_store.tsx
```

**Solution - Verify files exist**:
```bash
ls -la supabase/functions/server/
```

Should show:
- index.tsx
- kv_store.tsx

---

### Error: "Module not found" or "Cannot find package"

**Problem**: Deno can't find npm packages

**Solution**: Function code already has correct imports. Try deploying with `--no-verify-jwt` flag:
```bash
supabase functions deploy server --no-verify-jwt
```

---

### Error: "Invalid token" or "Authentication failed"

**Problem**: CLI session expired

**Solution**:
```bash
# Logout and login again
supabase logout
supabase login
supabase link --project-ref vshbsvsbvroqqyeumjdi
supabase functions deploy server
```

---

### Error: CLI works but deployment hangs

**Problem**: Network or firewall issues

**Solution**: Use manual deployment method below ⬇️

---

## 🎯 EASIEST METHOD: Manual Dashboard Deployment

**Use this if CLI isn't working!**

### Step 1: Go to Functions Dashboard
Open this link: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

### Step 2: Create New Function
1. Click the green **"Create a new function"** button
2. In the popup:
   - **Name**: `server`
   - Leave everything else default
3. Click **"Create function"**

### Step 3: Copy Main Function Code

**Open** `/supabase/functions/server/index.tsx` in your code editor

**Copy EVERYTHING** (all 502 lines)

**Paste** into the Supabase function editor (replaces the template)

### Step 4: Add KV Store File
1. In the function editor, look for **"Files"** sidebar on the left
2. Click the **"+"** icon next to "Files"
3. Enter filename: `kv_store.tsx`
4. Click "Create"
5. **Open** `/supabase/functions/server/kv_store.tsx` in your code editor
6. **Copy EVERYTHING**
7. **Paste** into the new kv_store.tsx file in Supabase

### Step 5: Deploy
1. Click the blue **"Deploy"** button (top right)
2. Wait for deployment (usually 10-30 seconds)
3. You should see **"Successfully deployed"** message

### Step 6: Verify Deployment
**Method 1 - In Dashboard:**
- You should see a green "Deployed" badge
- Status should show "Active"

**Method 2 - Test URL:**
Open this in your browser:
```
https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

Should display:
```json
{"status":"ok"}
```

✅ **If you see this, your function is deployed!**

---

## 🔐 Set Environment Variables (Important!)

After deployment, you MUST set these:

### Step 1: Get Service Role Key
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api
2. Under "Project API keys", find **"service_role"** 
3. Click **"Reveal"** button
4. **Copy** the long key

### Step 2: Set Variables in Dashboard
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions
2. Scroll to **"Function secrets"** section
3. Click **"Add new secret"**

**Add Secret 1:**
- Name: `SUPABASE_URL`
- Value: `https://vshbsvsbvroqqyeumjdi.supabase.co`
- Click "Add secret"

**Add Secret 2:**
- Name: `SUPABASE_SERVICE_ROLE_KEY`
- Value: [Paste the service role key you copied]
- Click "Add secret"

### Step 3: Redeploy (Important!)
After adding secrets, you MUST redeploy:
1. Go back to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server
2. Click **"Deploy"** again
3. Wait for deployment

---

## 🧪 Test Everything Works

### Test 1: Health Check
```bash
curl https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

**Expected**: `{"status":"ok"}`

### Test 2: Open Your App
1. Go to your Testify app
2. Sign in or sign up
3. Check browser console (F12)
4. Should NOT see "Failed to fetch" errors anymore

### Test 3: Navigate Pages
- Testimonies tab → Should load ✅
- Campaigns tab → Should load ✅
- Referrals tab → Should load ✅
- Progress tab → Should load ✅
- Profile tab → Should load ✅

---

## 🐛 Still Having Issues?

### Check Function Logs

**In Dashboard:**
1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server
2. Click **"Logs"** tab
3. Look for any error messages

**Common log errors**:

**"SUPABASE_URL is not defined"**
- Solution: Set environment variables (see above)

**"Database table doesn't exist"**
- Solution: Run SQL setup script from SUPABASE_SQL_SETUP.md

**"Failed to get user"**
- Solution: Check that service role key is correct

### Verify Database Table Exists

1. Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/editor
2. Look for table: `kv_store_b013cccc`
3. If it doesn't exist:
   - Go to SQL Editor: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/sql
   - Run the script from SUPABASE_SQL_SETUP.md

---

## 📋 Deployment Checklist

- [ ] Function created in dashboard (name: `server`)
- [ ] index.tsx code pasted
- [ ] kv_store.tsx file added
- [ ] Function deployed successfully
- [ ] Green "Deployed" badge visible
- [ ] Environment variables set (SUPABASE_URL)
- [ ] Environment variables set (SUPABASE_SERVICE_ROLE_KEY)
- [ ] Function redeployed after setting variables
- [ ] Health endpoint returns {"status":"ok"}
- [ ] Database table created (kv_store_b013cccc)
- [ ] App no longer shows "Failed to fetch" errors

---

## 🎥 Step-by-Step Visual Guide

### Creating Function in Dashboard

1. **Navigate to Functions**
   - URL: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions
   - Click "Create a new function"

2. **Name the Function**
   - Enter: `server`
   - Click "Create function"

3. **See Function Editor**
   - Left side: File tree
   - Middle: Code editor
   - Right side: Settings

4. **Clear Template Code**
   - Select all existing code (Ctrl+A or Cmd+A)
   - Delete it

5. **Paste Your Code**
   - Open `/supabase/functions/server/index.tsx`
   - Copy all (Ctrl+A, Ctrl+C)
   - Paste in editor (Ctrl+V)

6. **Add Second File**
   - Click "+" next to "Files" in left sidebar
   - Type: `kv_store.tsx`
   - Press Enter

7. **Add KV Store Code**
   - Open `/supabase/functions/server/kv_store.tsx`
   - Copy all
   - Paste in new file

8. **Deploy**
   - Click blue "Deploy" button (top right)
   - Wait for success message

9. **Add Secrets**
   - Go to Settings (gear icon)
   - Find "Environment variables" section
   - Add SUPABASE_URL
   - Add SUPABASE_SERVICE_ROLE_KEY

10. **Redeploy**
    - Click "Deploy" again
    - Done!

---

## 💡 Pro Tips

### Tip 1: Keep Dashboard Open
Keep your Supabase dashboard open in one tab and your code in another for easy copy-paste.

### Tip 2: Use Test Function
Before deploying the full function, test with this simple code:
```typescript
import { serve } from "https://deno.land/std@0.177.0/http/server.ts";

serve(() => new Response(JSON.stringify({ status: "ok" }), {
  headers: { "Content-Type": "application/json" },
}));
```

If this works, your deployment process is working.

### Tip 3: Check Each Step
Don't rush. Complete each step, verify it worked, then move to the next.

### Tip 4: Watch the Logs
After deployment, watch the logs while you test. They'll show exactly what's happening.

---

## 📞 What Specific Error Are You Seeing?

Tell me:
1. What command you ran
2. What error message you got
3. What step you're stuck on

And I'll give you the exact solution!

---

**"Be strong and of a good courage; be not afraid, neither be thou dismayed: for the Lord thy God is with thee whithersoever thou goest."** - Joshua 1:9

🚀 **You've got this! One step at a time.**

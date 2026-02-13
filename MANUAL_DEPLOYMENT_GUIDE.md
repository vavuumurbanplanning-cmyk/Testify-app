# 📸 Manual Deployment - Step by Step with Pictures

## 🎯 Goal: Deploy Edge Function Without CLI

**Time**: 10 minutes  
**Difficulty**: Easy  
**Requirements**: Just a web browser!

---

## Step 1: Open Functions Dashboard

**URL**: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

**What you'll see**:
- A page titled "Edge Functions"
- A green button "Create a new function"
- Maybe a list of existing functions (or empty if first time)

**Action**: Click the **"Create a new function"** button

---

## Step 2: Create Function

**A popup appears with these fields**:
- **Name**: Enter `server` (exactly, lowercase)
- **Region**: Leave as default
- **Template**: Leave as "HTTP Request"

**Action**: Click **"Create function"**

**Wait**: 5-10 seconds for function to be created

---

## Step 3: You're Now in the Function Editor

**What you'll see**:
- **Left sidebar**: File tree showing "index.ts"
- **Middle**: Code editor with template code
- **Right sidebar**: Settings and info
- **Top right**: Blue "Deploy" button

**What the template code looks like**:
```typescript
import { serve } from "https://deno.land/std@0.177.0/http/server.ts"

serve(async (req) => {
  // ... some default code
})
```

---

## Step 4: Replace Template Code

**Action 1**: In the code editor:
- Click anywhere in the code
- Press **Ctrl+A** (Windows/Linux) or **Cmd+A** (Mac) to select all
- Press **Delete** to clear it

**Action 2**: Open your code editor on your computer:
- Navigate to: `/supabase/functions/server/index.tsx`
- Press **Ctrl+A** (Windows/Linux) or **Cmd+A** (Mac) to select all
- Press **Ctrl+C** (Windows/Linux) or **Cmd+C** (Mac) to copy

**Action 3**: Back in Supabase dashboard:
- Click in the empty code editor
- Press **Ctrl+V** (Windows/Linux) or **Cmd+V** (Mac) to paste

**You should now see**:
```typescript
import { Hono } from "npm:hono";
import { cors } from "npm:hono/cors";
import { logger } from "npm:hono/logger";
// ... lots more code
```

---

## Step 5: Add the KV Store File

**Look at left sidebar** under "Files":
- You should see "index.tsx" (the file you just edited)

**Action 1**: Click the **"+"** icon next to "Files" at the top of the left sidebar

**A popup appears**:
- Field asking for filename

**Action 2**: Type exactly: `kv_store.tsx`

**Action 3**: Press **Enter** or click "Create"

**Result**: A new empty file `kv_store.tsx` appears in the left sidebar and opens in the editor

---

## Step 6: Add KV Store Code

**Action 1**: In your computer's code editor:
- Navigate to: `/supabase/functions/server/kv_store.tsx`
- Press **Ctrl+A** (Windows/Linux) or **Cmd+A** (Mac) to select all
- Press **Ctrl+C** (Windows/Linux) or **Cmd+C** (Mac) to copy

**Action 2**: Back in Supabase dashboard (kv_store.tsx should be open):
- Click in the empty editor
- Press **Ctrl+V** (Windows/Linux) or **Cmd+V** (Mac) to paste

**You should now see code starting with**:
```typescript
import { createClient } from 'npm:@supabase/supabase-js@2';

const TABLE_NAME = 'kv_store_b013cccc';
// ... more code
```

---

## Step 7: Deploy the Function

**Action**: Click the blue **"Deploy"** button in the top right

**What happens**:
- Button changes to "Deploying..."
- A progress indicator appears
- Wait 10-30 seconds

**Success looks like**:
- Green checkmark appears
- Message: "Successfully deployed"
- Status changes to "Deployed" (green badge)

**If deployment fails**:
- Check you copied both files completely
- Look at error message for clues
- See troubleshooting section below

---

## Step 8: Set Environment Variables

**This is CRITICAL - function won't work without these!**

**Action 1**: Open new tab and go to:
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api

**Action 2**: Scroll down to "Project API keys"

**Action 3**: Find the row labeled **"service_role"** with "(secret)" label

**Action 4**: Click the **"Reveal"** button (eye icon)

**Action 5**: Click the **"Copy"** button to copy the key

**IMPORTANT**: This key is secret! Don't share it publicly.

---

## Step 9: Add Environment Variables to Function

**Action 1**: Go to function settings:
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions

**Action 2**: Scroll down to **"Edge Function secrets"** section

**Action 3**: Click **"Add new secret"** button

**For first secret**:
- **Name field**: Type `SUPABASE_URL`
- **Value field**: Type `https://vshbsvsbvroqqyeumjdi.supabase.co`
- Click **"Add secret"** or **"Save"**

**For second secret**:
- Click **"Add new secret"** again
- **Name field**: Type `SUPABASE_SERVICE_ROLE_KEY`
- **Value field**: Paste the service role key you copied earlier
- Click **"Add secret"** or **"Save"**

**You should now see**:
```
SUPABASE_URL                      https://vshbsvsbvroqqyeumjdi.supabase.co
SUPABASE_SERVICE_ROLE_KEY         eyJh... (hidden)
```

---

## Step 10: Redeploy Function

**IMPORTANT**: After adding environment variables, you MUST redeploy!

**Action 1**: Go back to your function:
https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions/server

**Action 2**: Click the **"Deploy"** button again (even though it's already deployed)

**Action 3**: Wait for deployment to complete

**Why?**: The function needs to be restarted to pick up the new environment variables

---

## Step 11: Test Your Deployment

### Test 1: Health Check URL

**Open this URL in your browser**:
```
https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health
```

**You should see exactly this**:
```json
{"status":"ok"}
```

✅ **If you see this, congratulations! Your edge function is deployed and working!**

❌ **If you see an error**:
- Check that you added the environment variables
- Verify you redeployed after adding them
- Check function logs (next step)

### Test 2: Check Function Logs

**Action**: In the function dashboard, click the **"Logs"** tab

**What to look for**:
- ✅ Recent requests to `/health` endpoint
- ✅ Status code 200
- ❌ Any error messages

**Common errors in logs**:
```
SUPABASE_URL is not defined
```
**Solution**: You forgot to add environment variables or didn't redeploy

```
Database table doesn't exist
```
**Solution**: Run the SQL setup script from SUPABASE_SQL_SETUP.md

---

## Step 12: Test in Your App

**Action 1**: Open your Testify application in a browser

**Action 2**: Sign in (or sign up with a new account)

**Action 3**: Open browser console (Press **F12**, click "Console" tab)

**What you should NOT see**:
- ❌ "Failed to fetch profile"
- ❌ "Failed to fetch testimonies"

**What you SHOULD see**:
- ✅ Profile loaded successfully
- ✅ Pages loading without errors
- ✅ Can navigate to all tabs

**Action 4**: Try creating data:
- Go to Testimonies tab → Click "Share Testimony"
- Go to Campaigns tab → Click "Create Campaign"
- Go to Progress tab → Click "Log Progress"

**All should work without errors!**

---

## 🎉 Success Checklist

- [ ] Function created in dashboard (name: `server`)
- [ ] index.tsx code pasted (502 lines starting with `import { Hono }`)
- [ ] kv_store.tsx file added
- [ ] kv_store.tsx code pasted (starting with `import { createClient }`)
- [ ] Function deployed (green "Deployed" badge)
- [ ] SUPABASE_URL environment variable added
- [ ] SUPABASE_SERVICE_ROLE_KEY environment variable added
- [ ] Function redeployed after adding variables
- [ ] Health URL returns `{"status":"ok"}`
- [ ] App loads without "Failed to fetch" errors
- [ ] Can sign in/up successfully
- [ ] All pages load (Testimonies, Campaigns, etc.)
- [ ] Can create testimonies/campaigns/progress

---

## 🐛 Troubleshooting

### Issue: Can't find the "+" to add new file

**Solution**: 
- Look in the left sidebar where files are listed
- There should be a small "+" icon near "Files" heading
- If you don't see it, try clicking on "index.tsx" first
- Then look for a menu with "New file" option

### Issue: Deployment fails with "Syntax error"

**Solution**:
- Make sure you copied the ENTIRE file
- Check that you didn't accidentally cut off the beginning or end
- Try copying again from your code editor

### Issue: Environment variables section not found

**Solution**:
- Make sure you're at: `.../settings/functions` (not `.../functions/server`)
- Scroll down the page - it's usually near the bottom
- Look for "Edge Function secrets" or "Environment variables"

### Issue: Health URL shows 404

**Solution**:
- Check the URL is exactly: `https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health`
- Verify function name is `server` (not "Server" or anything else)
- Check function status is "Deployed" (green)

### Issue: App still shows "Failed to fetch"

**Solutions**:
1. Check environment variables are set
2. Verify you redeployed after adding them
3. Run SQL setup script (SUPABASE_SQL_SETUP.md)
4. Check function logs for specific errors
5. Clear browser cache and refresh app

---

## 📁 File Locations Reference

**On your computer**:
```
/supabase
  /functions
    /server
      index.tsx       ← Copy this to Supabase dashboard
      kv_store.tsx    ← And this too
```

**In Supabase dashboard after deployment**:
```
server (function)
├── index.tsx       ← Your main function code
└── kv_store.tsx    ← Your database helper code
```

---

## 🔄 Quick Reference: Copy-Paste Steps

1. **Create function** (name: `server`)
2. **Copy** `/supabase/functions/server/index.tsx`
3. **Paste** into Supabase index.tsx
4. **Add file** `kv_store.tsx`
5. **Copy** `/supabase/functions/server/kv_store.tsx`
6. **Paste** into Supabase kv_store.tsx
7. **Deploy**
8. **Add secret**: `SUPABASE_URL` = `https://vshbsvsbvroqqyeumjdi.supabase.co`
9. **Add secret**: `SUPABASE_SERVICE_ROLE_KEY` = [your key]
10. **Redeploy**
11. **Test**: Open health URL
12. **Verify**: App works without errors

---

**"I can do all things through Christ which strengtheneth me."** - Philippians 4:13

✨ **Follow each step carefully and you'll succeed!**

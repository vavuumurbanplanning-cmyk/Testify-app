# 🎯 COPY-PASTE DEPLOYMENT - 5 MINUTES

## The Error is FIXED! Just follow these exact steps:

---

## 📝 Step 1: Create Function in Dashboard

**Go to**: https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/functions

**Click**: Green "Create a new function" button

**Type**: `server`

**Click**: "Create function"

✅ Done! Move to Step 2.

---

## 📝 Step 2: Replace index Code

**In Supabase editor (the code box you see)**:
1. Press `Ctrl+A` (or `Cmd+A` on Mac) to select all
2. Press `Delete`
3. Leave it empty for now

**Now copy this ENTIRE code below** (scroll down, it's long):

```typescript
import { Hono } from "npm:hono";
import { cors } from "npm:hono/cors";
import { logger } from "npm:hono/logger";
import { createClient } from "npm:@supabase/supabase-js@2";
import * as kv from "./kv_store.ts";

const app = new Hono();

// Enable logger
app.use('*', logger(console.log));

// Enable CORS for all routes and methods
app.use(
  "/*",
  cors({
    origin: "*",
    allowHeaders: ["Content-Type", "Authorization"],
    allowMethods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    exposeHeaders: ["Content-Length"],
    maxAge: 600,
  }),
);

// Initialize Supabase client
const supabaseUrl = Deno.env.get('SUPABASE_URL') || '';
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') || '';

// Helper to generate referral code
const generateReferralCode = () => {
  return Math.random().toString(36).substring(2, 10).toUpperCase();
};

// Health check endpoint
app.get("/make-server-b013cccc/health", (c) => {
  return c.json({ status: "ok" });
});

// Get user profile (with auto-creation)
app.get("/make-server-b013cccc/profile", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    let profile = await kv.get(`user:${user.id}`);
    
    if (!profile) {
      // Auto-create profile if it doesn't exist
      profile = {
        id: user.id,
        email: user.email,
        name: user.user_metadata?.name || 'Anonymous User',
        createdAt: new Date().toISOString(),
        soulWinningGoal: 10,
        soulsSaved: 0,
        referralCode: generateReferralCode(),
        referredBy: user.user_metadata?.referred_by_code || null,
        bio: '',
        location: '',
        phone: '',
        website: ''
      };
      await kv.set(`user:${user.id}`, profile);
    } else if (!profile.referralCode) {
      // Migration: add referral code if missing
      profile.referralCode = generateReferralCode();
      await kv.set(`user:${user.id}`, profile);
    }

    return c.json({ profile });
  } catch (error) {
    console.log(`Get profile error: ${error}`);
    return c.json({ error: "Failed to get profile" }, 500);
  }
});

// Update user profile
app.put("/make-server-b013cccc/profile", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const updates = await c.req.json();
    const currentProfile = await kv.get(`user:${user.id}`);
    
    if (!currentProfile) {
      return c.json({ error: "Profile not found" }, 404);
    }
    
    const updatedProfile = { ...currentProfile, ...updates };
    await kv.set(`user:${user.id}`, updatedProfile);

    return c.json({ profile: updatedProfile });
  } catch (error) {
    console.log(`Update profile error: ${error}`);
    return c.json({ error: "Failed to update profile" }, 500);
  }
});

// Create testimony
app.post("/make-server-b013cccc/testimonies", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { title, content, category, media } = await c.req.json();
    const testimonyId = crypto.randomUUID();
    const profile = await kv.get(`user:${user.id}`);

    const testimony = {
      id: testimonyId,
      userId: user.id,
      userName: profile?.name || 'Anonymous',
      title,
      content,
      category: category || 'General',
      media: media || [],
      createdAt: new Date().toISOString(),
      likes: 0,
      comments: []
    };

    await kv.set(`testimony:${testimonyId}`, testimony);

    return c.json({ testimony });
  } catch (error) {
    console.log(`Create testimony error: ${error}`);
    return c.json({ error: "Failed to create testimony" }, 500);
  }
});

// Get all testimonies
app.get("/make-server-b013cccc/testimonies", async (c) => {
  try {
    const testimonies = await kv.getByPrefix('testimony:');
    const sortedTestimonies = testimonies.sort((a: any, b: any) => 
      new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()
    );
    return c.json({ testimonies: sortedTestimonies });
  } catch (error) {
    console.log(`Get testimonies error: ${error}`);
    return c.json({ error: "Failed to get testimonies" }, 500);
  }
});

// Like testimony
app.post("/make-server-b013cccc/testimonies/:id/like", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const testimonyId = c.req.param('id');
    const testimony = await kv.get(`testimony:${testimonyId}`);
    
    if (!testimony) {
      return c.json({ error: "Testimony not found" }, 404);
    }

    testimony.likes = (testimony.likes || 0) + 1;
    await kv.set(`testimony:${testimonyId}`, testimony);

    return c.json({ testimony });
  } catch (error) {
    console.log(`Like testimony error: ${error}`);
    return c.json({ error: "Failed to like testimony" }, 500);
  }
});

// Add comment to testimony
app.post("/make-server-b013cccc/testimonies/:id/comments", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const testimonyId = c.req.param('id');
    const { content } = await c.req.json();
    const profile = await kv.get(`user:${user.id}`);
    
    const testimony = await kv.get(`testimony:${testimonyId}`);
    if (!testimony) {
      return c.json({ error: "Testimony not found" }, 404);
    }

    const comment = {
      id: crypto.randomUUID(),
      userId: user.id,
      userName: profile?.name || 'Anonymous',
      content,
      createdAt: new Date().toISOString()
    };

    testimony.comments = testimony.comments || [];
    testimony.comments.push(comment);
    await kv.set(`testimony:${testimonyId}`, testimony);

    return c.json({ comment });
  } catch (error) {
    console.log(`Comment error: ${error}`);
    return c.json({ error: "Failed to add comment" }, 500);
  }
});

// Create campaign
app.post("/make-server-b013cccc/campaigns", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { title, description, targetSouls, startDate, endDate, location } = await c.req.json();
    const campaignId = crypto.randomUUID();
    const profile = await kv.get(`user:${user.id}`);

    const campaign = {
      id: campaignId,
      userId: user.id,
      userName: profile?.name || 'Anonymous',
      title,
      description,
      targetSouls,
      currentSouls: 0,
      startDate,
      endDate,
      location,
      participants: [user.id],
      createdAt: new Date().toISOString()
    };

    await kv.set(`campaign:${campaignId}`, campaign);

    return c.json({ campaign });
  } catch (error) {
    console.log(`Create campaign error: ${error}`);
    return c.json({ error: "Failed to create campaign" }, 500);
  }
});

// Get all campaigns
app.get("/make-server-b013cccc/campaigns", async (c) => {
  try {
    const campaigns = await kv.getByPrefix('campaign:');
    const sortedCampaigns = campaigns.sort((a: any, b: any) => 
      new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()
    );
    return c.json({ campaigns: sortedCampaigns });
  } catch (error) {
    console.log(`Get campaigns error: ${error}`);
    return c.json({ error: "Failed to get campaigns" }, 500);
  }
});

// Join campaign
app.post("/make-server-b013cccc/campaigns/:id/join", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const campaignId = c.req.param('id');
    const campaign = await kv.get(`campaign:${campaignId}`);
    
    if (!campaign) {
      return c.json({ error: "Campaign not found" }, 404);
    }

    if (!campaign.participants.includes(user.id)) {
      campaign.participants.push(user.id);
      await kv.set(`campaign:${campaignId}`, campaign);
    }

    return c.json({ campaign });
  } catch (error) {
    console.log(`Join campaign error: ${error}`);
    return c.json({ error: "Failed to join campaign" }, 500);
  }
});

// Update campaign progress
app.post("/make-server-b013cccc/campaigns/:id/progress", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const campaignId = c.req.param('id');
    const { soulsAdded } = await c.req.json();
    
    const campaign = await kv.get(`campaign:${campaignId}`);
    
    if (!campaign) {
      return c.json({ error: "Campaign not found" }, 404);
    }

    campaign.currentSouls = (campaign.currentSouls || 0) + soulsAdded;
    await kv.set(`campaign:${campaignId}`, campaign);

    return c.json({ campaign });
  } catch (error) {
    console.log(`Update campaign progress error: ${error}`);
    return c.json({ error: "Failed to update campaign progress" }, 500);
  }
});

// Add soul winning progress
app.post("/make-server-b013cccc/progress", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { soulsWon, notes, date } = await c.req.json();
    const progressId = crypto.randomUUID();

    const progress = {
      id: progressId,
      userId: user.id,
      soulsWon,
      notes,
      date: date || new Date().toISOString(),
      createdAt: new Date().toISOString()
    };

    await kv.set(`progress:${user.id}:${progressId}`, progress);

    // Update user's total souls saved
    const profile = await kv.get(`user:${user.id}`);
    if (profile) {
      profile.soulsSaved = (profile.soulsSaved || 0) + soulsWon;
      await kv.set(`user:${user.id}`, profile);
    }

    return c.json({ progress, profile });
  } catch (error) {
    console.log(`Add progress error: ${error}`);
    return c.json({ error: "Failed to add progress" }, 500);
  }
});

// Get user's progress history
app.get("/make-server-b013cccc/progress", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const progressEntries = await kv.getByPrefix(`progress:${user.id}:`);
    const sortedProgress = progressEntries.sort((a: any, b: any) => 
      new Date(b.date).getTime() - new Date(a.date).getTime()
    );

    return c.json({ progress: sortedProgress });
  } catch (error) {
    console.log(`Get progress error: ${error}`);
    return c.json({ error: "Failed to get progress" }, 500);
  }
});

// Get referral stats
app.get("/make-server-b013cccc/referrals", async (c) => {
  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey);
    const accessToken = c.req.header('Authorization')?.split(' ')[1];
    
    if (!accessToken) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const { data: { user }, error } = await supabase.auth.getUser(accessToken);
    
    if (error || !user) {
      return c.json({ error: "Unauthorized" }, 401);
    }

    const profile = await kv.get(`user:${user.id}`);
    if (!profile) {
      return c.json({ error: "Profile not found" }, 404);
    }

    const referralCode = profile.referralCode;
    
    // Get all users
    const allUsers = await kv.getByPrefix('user:');
    
    // Filter referrals
    const referrals = allUsers.filter((u: any) => u.referredBy === referralCode);
    
    const stats = {
      totalReferrals: referrals.length,
      activeSoulWinners: referrals.filter((u: any) => u.soulsSaved > 0).length,
      totalSoulsFromReferrals: referrals.reduce((acc: number, u: any) => acc + (u.soulsSaved || 0), 0),
      referralCode: referralCode,
      referrals: referrals.map((u: any) => ({
        id: u.id,
        referredUserName: u.name,
        referredUserEmail: u.email,
        joinedAt: u.createdAt,
        soulsWonByReferral: u.soulsSaved || 0
      }))
    };

    return c.json(stats);
  } catch (error) {
    console.log(`Get referrals error: ${error}`);
    return c.json({ error: "Failed to get referrals" }, 500);
  }
});

Deno.serve(app.fetch);
```

**Paste it** into the empty Supabase editor (Ctrl+V or Cmd+V)

✅ Done! Move to Step 3.

---

## 📝 Step 3: Add kv_store.ts File

**In the Supabase editor left sidebar**:
1. Look for the file list (should show "index.ts" or similar)
2. Find a **"+" icon** or **"Add file"** button
3. Click it
4. Type exactly: `kv_store.ts`
5. Press Enter

A new empty file opens.

**Now copy this code** (continues on next page):

```typescript
/* AUTOGENERATED FILE - DO NOT EDIT CONTENTS */

/* Table schema:
CREATE TABLE kv_store_b013cccc (
  key TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);
*/

// View at https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/database/tables

// This file provides a simple key-value interface for storing Figma Make data. It should be adequate for most small-scale use cases.
import { createClient } from "jsr:@supabase/supabase-js@2.49.8";

const client = () => createClient(
  Deno.env.get("SUPABASE_URL"),
  Deno.env.get("SUPABASE_SERVICE_ROLE_KEY"),
);

// Set stores a key-value pair in the database.
export const set = async (key: string, value: any): Promise<void> => {
  const supabase = client()
  const { error } = await supabase.from("kv_store_b013cccc").upsert({
    key,
    value
  });
  if (error) {
    throw new Error(error.message);
  }
};

// Get retrieves a key-value pair from the database.
export const get = async (key: string): Promise<any> => {
  const supabase = client()
  const { data, error } = await supabase.from("kv_store_b013cccc").select("value").eq("key", key).maybeSingle();
  if (error) {
    throw new Error(error.message);
  }
  return data?.value;
};

// Delete deletes a key-value pair from the database.
export const del = async (key: string): Promise<void> => {
  const supabase = client()
  const { error } = await supabase.from("kv_store_b013cccc").delete().eq("key", key);
  if (error) {
    throw new Error(error.message);
  }
};

// Sets multiple key-value pairs in the database.
export const mset = async (keys: string[], values: any[]): Promise<void> => {
  const supabase = client()
  const { error } = await supabase.from("kv_store_b013cccc").upsert(keys.map((k, i) => ({ key: k, value: values[i] })));
  if (error) {
    throw new Error(error.message);
  }
};

// Gets multiple key-value pairs from the database.
export const mget = async (keys: string[]): Promise<any[]> => {
  const supabase = client()
  const { data, error } = await supabase.from("kv_store_b013cccc").select("value").in("key", keys);
  if (error) {
    throw new Error(error.message);
  }
  return data?.map((d) => d.value) ?? [];
};

// Deletes multiple key-value pairs from the database.
export const mdel = async (keys: string[]): Promise<void> => {
  const supabase = client()
  const { error } = await supabase.from("kv_store_b013cccc").delete().in("key", keys);
  if (error) {
    throw new Error(error.message);
  }
};

// Search for key-value pairs by prefix.
export const getByPrefix = async (prefix: string): Promise<any[]> => {
  const supabase = client()
  const { data, error } = await supabase.from("kv_store_b013cccc").select("key, value").like("key", prefix + "%");
  if (error) {
    throw new Error(error.message);
  }
  return data?.map((d) => d.value) ?? [];
};
```

**Paste it** into the kv_store.ts file

✅ Done! Move to Step 4.

---

## 📝 Step 4: Deploy the Function

**Find** the blue **"Deploy"** button (usually top right)

**Click** it

**Wait** 10-30 seconds for deployment to complete

You should see a success message!

✅ Done! Move to Step 5.

---

## 📝 Step 5: Get Your Service Role Key

**Open new tab**, go to:
https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/settings/api

**Scroll** to "Project API keys"

**Find** the row that says **"service_role"** (with "secret" label)

**Click** the **"Reveal"** button (eye icon)

**Click** the **"Copy"** button

✅ You now have the key copied! Move to Step 6.

---

## 📝 Step 6: Add Environment Variables

**Go to**:
https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/settings/functions

**Scroll** to "Edge Function secrets" section

**Click** "Add new secret"

**First secret**:
- Name: `SUPABASE_URL`
- Value: `https://dexivqemmmtglamilpbs.supabase.co`
- Click "Add" or "Save"

**Click** "Add new secret" again

**Second secret**:
- Name: `SUPABASE_SERVICE_ROLE_KEY`
- Value: [Paste the key you copied in Step 5]
- Click "Add" or "Save"

✅ Done! Move to Step 7.

---

## 📝 Step 7: Redeploy (Important!)

**Go back** to your function:
https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/functions/server

**Click** the blue **"Deploy"** button again

**Wait** for it to say "Successfully deployed"

✅ Done! Move to Step 8.

---

## 📝 Step 8: Test It Works!

**Open this URL** in a new tab:
```
https://dexivqemmmtglamilpbs.supabase.co/functions/v1/server/make-server-b013cccc/health
```

**You should see exactly**:
```json
{"status":"ok"}
```

✅ **If you see this, IT WORKED! You're done!** 🎉

---

## 🎉 SUCCESS! What Now?

1. Open your Testify app
2. Sign in or sign up
3. All "Failed to fetch" errors should be GONE
4. All pages should load properly
5. You can create testimonies, campaigns, track progress
6. Everything works!

---

## Need help? Look at MODULE_ERROR_FIXED.md for troubleshooting!
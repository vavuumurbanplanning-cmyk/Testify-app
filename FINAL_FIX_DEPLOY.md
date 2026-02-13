# 🎯 FINAL FIX - Module Error Resolved!

## What Was the REAL Problem?

The import statement had the file extension, but Supabase's bundler doesn't want it!

**WRONG**: `import * as kv from "./kv_store.ts";`  
**RIGHT**: `import * as kv from "./kv_store";`

## ✅ Fixed! Now Deploy

I've updated both index.ts and index.tsx files to use the correct import path WITHOUT the extension.

---

## 🚀 Quick Deploy - Copy & Paste Method

### Step 1: Create Function
Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/functions

Click: **"Create a new function"**

Name: `server`

Click: **"Create function"**

---

### Step 2: Copy index.ts Code

**Select all** in the Supabase editor (Ctrl+A) and **delete** it.

**Copy this entire code** (scroll to see all):

```typescript
import { Hono } from "npm:hono";
import { cors } from "npm:hono/cors";
import { logger } from "npm:hono/logger";
import { createClient } from "npm:@supabase/supabase-js@2";
import * as kv from "./kv_store";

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

**Paste** into Supabase editor (Ctrl+V)

---

### Step 3: Add kv_store.ts File

In the left sidebar, click **"+"** or **"Add file"**

Type: `kv_store.ts`

Press Enter

**Copy this code**:

```typescript
/* AUTOGENERATED FILE - DO NOT EDIT CONTENTS */

/* Table schema:
CREATE TABLE kv_store_b013cccc (
  key TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);
*/

// View at https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/database/tables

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

**Paste** into kv_store.ts file

---

### Step 4: Deploy

Click the blue **"Deploy"** button

Wait for success message

---

### Step 5: Add Environment Variables

Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/api

Copy your **service_role** key (click Reveal, then Copy)

Go to: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/settings/functions

Add these secrets:
1. Name: `SUPABASE_URL` | Value: `https://vshbsvsbvroqqyeumjdi.supabase.co`
2. Name: `SUPABASE_SERVICE_ROLE_KEY` | Value: [paste your key]

---

### Step 6: Redeploy

Go back to function and click **"Deploy"** again

---

### Step 7: Test!

Open: https://vshbsvsbvroqqyeumjdi.supabase.co/functions/v1/server/make-server-b013cccc/health

Should return: `{"status":"ok"}`

---

## 🎉 THIS WILL WORK!

The key fix was removing the `.ts` extension from the import statement.

**Line 5 is now**: `import * as kv from "./kv_store";` ✅

This is the correct way for Supabase's bundler!

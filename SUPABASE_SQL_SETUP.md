# 🎯 Testify - Master SQL Setup Guide

To get your app working perfectly, you **MUST** run the SQL script below in your Supabase SQL Editor. This script creates the unified data store that powers your entire global soul-winning application.

---

### 📋 Setup Instructions

1.  **Open Supabase SQL Editor**:
    Go to: [https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/sql](https://supabase.com/dashboard/project/dexivqemmmtglamilpbs/sql)

2.  **Create a New Query**:
    Click the **"New query"** button.

3.  **Copy and Run This Script**:
    Paste the entire block below and click **"Run"**.

```sql
-- ==========================================
-- 1. Create the Master Data Table
-- ==========================================
-- This single table stores ALL app data (Profiles, Testimonies, Campaigns, etc.)
CREATE TABLE IF NOT EXISTS kv_store_b013cccc (
  key TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);

-- ==========================================
-- 2. Security Configuration
-- ==========================================
-- Disable RLS because the app uses the Service Role Key via Edge Functions
-- which is secure and bypasses RLS automatically.
ALTER TABLE kv_store_b013cccc DISABLE ROW LEVEL SECURITY;

-- ==========================================
-- 3. Performance Optimization
-- ==========================================
-- Add an index for lightning-fast data retrieval by key prefix
CREATE INDEX IF NOT EXISTS idx_key_prefix ON kv_store_b013cccc (key text_pattern_ops);

-- ==========================================
-- 4. Remove Old Triggers (if they exist)
-- ==========================================
-- These can block user signups if they fail, so we remove them
DROP TRIGGER IF EXISTS on_auth_user_created ON auth.users;
DROP FUNCTION IF EXISTS handle_new_user();

-- ==========================================
-- 5. Create Storage Bucket for Media Files
-- ==========================================
-- Create testimonies bucket if it doesn't exist
INSERT INTO storage.buckets (id, name, public)
VALUES ('testimonies', 'testimonies', true)
ON CONFLICT (id) DO NOTHING;

-- Set up storage policies for authenticated users
DROP POLICY IF EXISTS "Authenticated users can upload" ON storage.objects;
CREATE POLICY "Authenticated users can upload"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'testimonies');

DROP POLICY IF EXISTS "Public can view" ON storage.objects;
CREATE POLICY "Public can view"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'testimonies');

DROP POLICY IF EXISTS "Users can update own files" ON storage.objects;
CREATE POLICY "Users can update own files"
ON storage.objects FOR UPDATE
TO authenticated
USING (bucket_id = 'testimonies' AND auth.uid()::text = (storage.foldername(name))[1]);

DROP POLICY IF EXISTS "Users can delete own files" ON storage.objects;
CREATE POLICY "Users can delete own files"
ON storage.objects FOR DELETE
TO authenticated
USING (bucket_id = 'testimonies' AND auth.uid()::text = (storage.foldername(name))[1]);

-- ==========================================
-- 6. Verification
-- ==========================================
-- Run this to verify the table is ready:
SELECT 'Database is ready! Profiles will be auto-created by the app.' as status;
```

---

### ✅ What's Now Supported
Once this script is run, the following features will be active:

*   **Automatic Profile Creation**: Profiles are created by the app after successful signup.
*   **Referral Tracking**: Referral codes are automatically processed and linked.
*   **Social Testimonies**: Posting and viewing stories of God's work with images, videos, and audio.
*   **Media Storage**: Secure upload and storage of testimony media files.
*   **Global Campaigns**: Creating and joining soul-winning efforts worldwide.
*   **Referral System**: Inviting others and tracking souls won through your network.
*   **Progress Tracking**: Logging personal evangelism milestones.
*   **User Profiles**: Saving bios, goals, and contact info.

---

### 🔍 Troubleshooting

**Error: "relation kv_store_b013cccc already exists"**
*   **Solution**: This is good! It means your database is already set up. You can safely ignore this message.

**Error: "Failed to fetch testimonies" in the app**
*   **Cause 1**: The SQL script above hasn't been run yet.
*   **Cause 2**: The Supabase Edge Function 'server' hasn't been deployed.
*   **Cause 3**: The Supabase project ID in your code doesn't match your actual project.

**Error: "Database error saving new user"**
*   **Cause**: An old database trigger is blocking signups. Run the SQL script above to remove it.
*   **Check**: The script will automatically remove any problematic triggers.

**Error: "Failed to upload media"**
*   **Cause**: Storage bucket policies haven't been configured. Run the SQL script above to set them up.
*   **Check**: Go to Storage in your Supabase dashboard and verify the 'testimonies' bucket exists.

**Want to Reset Your Data?**
If you want to clear all app data and start fresh:
```sql
-- Drop the table to clear all data
DROP TABLE IF EXISTS kv_store_b013cccc;
-- Drop storage bucket (warning: deletes all media)
DELETE FROM storage.buckets WHERE id = 'testimonies';
-- Then run the CREATE TABLE and bucket creation blocks again.
```

---

**"Go ye into all the world, and preach the gospel to every creature." - Mark 16:15**
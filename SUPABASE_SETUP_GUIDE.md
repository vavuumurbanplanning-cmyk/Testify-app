# 🎉 Fresh Supabase Setup Guide for Testify

## Overview

The app now uses **Supabase Database** (PostgreSQL) instead of edge functions for a more robust backend. This makes it easier to set up and manage!

---

## 🚀 Step 1: Create Fresh Supabase Project

1. Go to [https://supabase.com](https://supabase.com)
2. Click "Start your project"
3. Sign in or create account
4. Click "New project"
5. Choose your organization
6. Fill in:
   - **Project name**: Testify
   - **Database password**: (save this securely!)
   - **Region**: Choose closest to your users
7. Click "Create new project"
8. Wait 2-3 minutes for setup

---

## 📊 Step 2: Create Database Tables

Go to **SQL Editor** in your Supabase dashboard and run these commands:

### 1. Create Profiles Table

```sql
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  name TEXT,
  avatar_url TEXT,
  souls_won INTEGER DEFAULT 0,
  referral_code TEXT UNIQUE,
  referred_by UUID REFERENCES profiles(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Policies: Everyone can read profiles
CREATE POLICY "Profiles are viewable by everyone" 
  ON profiles FOR SELECT 
  USING (true);

-- Users can update their own profile
CREATE POLICY "Users can update own profile" 
  ON profiles FOR UPDATE 
  USING (auth.uid() = id);

-- Users can insert their own profile
CREATE POLICY "Users can insert own profile" 
  ON profiles FOR INSERT 
  WITH CHECK (auth.uid() = id);
```

### 2. Create Testimonies Table

```sql
CREATE TABLE testimonies (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  category TEXT DEFAULT 'General',
  location TEXT,
  media JSONB,
  tags TEXT[],
  is_featured BOOLEAN DEFAULT false,
  likes TEXT[] DEFAULT '{}',
  bookmarks TEXT[] DEFAULT '{}',
  comments JSONB DEFAULT '[]',
  views INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE testimonies ENABLE ROW LEVEL SECURITY;

-- Everyone can read testimonies
CREATE POLICY "Testimonies are viewable by everyone" 
  ON testimonies FOR SELECT 
  USING (true);

-- Authenticated users can create testimonies
CREATE POLICY "Authenticated users can create testimonies" 
  ON testimonies FOR INSERT 
  WITH CHECK (auth.uid() = user_id);

-- Users can update their own testimonies
CREATE POLICY "Users can update own testimonies" 
  ON testimonies FOR UPDATE 
  USING (auth.uid() = user_id);

-- Users can delete their own testimonies
CREATE POLICY "Users can delete own testimonies" 
  ON testimonies FOR DELETE 
  USING (auth.uid() = user_id);
```

### 3. Create Campaigns Table

```sql
CREATE TABLE campaigns (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) NOT NULL,
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  category TEXT DEFAULT 'General',
  target_souls INTEGER NOT NULL,
  current_souls INTEGER DEFAULT 0,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  location TEXT NOT NULL,
  participants TEXT[] DEFAULT '{}',
  updates JSONB DEFAULT '[]',
  prayer_requests JSONB DEFAULT '[]',
  resources JSONB DEFAULT '[]',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE campaigns ENABLE ROW LEVEL SECURITY;

-- Everyone can read campaigns
CREATE POLICY "Campaigns are viewable by everyone" 
  ON campaigns FOR SELECT 
  USING (true);

-- Authenticated users can create campaigns
CREATE POLICY "Authenticated users can create campaigns" 
  ON campaigns FOR INSERT 
  WITH CHECK (auth.uid() = user_id);

-- Participants can update campaigns
CREATE POLICY "Participants can update campaigns" 
  ON campaigns FOR UPDATE 
  USING (auth.uid() = ANY(participants) OR auth.uid() = user_id);

-- Creators can delete campaigns
CREATE POLICY "Creators can delete campaigns" 
  ON campaigns FOR DELETE 
  USING (auth.uid() = user_id);
```

### 4. Create Function to Auto-Create Profile

```sql
-- Function to create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, name, avatar_url, referral_code)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'full_name', NEW.raw_user_meta_data->>'name', SPLIT_PART(NEW.email, '@', 1)),
    COALESCE(NEW.raw_user_meta_data->>'avatar_url', NEW.raw_user_meta_data->>'picture'),
    UPPER(SUBSTRING(MD5(NEW.id::text) FROM 1 FOR 8))
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger to call function on signup
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();
```

### 5. Create Indexes for Performance

```sql
-- Indexes for better query performance
CREATE INDEX testimonies_user_id_idx ON testimonies(user_id);
CREATE INDEX testimonies_created_at_idx ON testimonies(created_at DESC);
CREATE INDEX testimonies_category_idx ON testimonies(category);

CREATE INDEX campaigns_user_id_idx ON campaigns(user_id);
CREATE INDEX campaigns_start_date_idx ON campaigns(start_date);
CREATE INDEX campaigns_end_date_idx ON campaigns(end_date);
CREATE INDEX campaigns_location_idx ON campaigns(location);

CREATE INDEX profiles_referral_code_idx ON profiles(referral_code);
```

---

## 🔐 Step 3: Configure Authentication

### Enable Social Login

1. In Supabase Dashboard, go to **Authentication** → **Providers**

2. **Enable Google OAuth:**
   - Toggle Google on
   - Get credentials from [Google Cloud Console](https://console.cloud.google.com/)
   - Create OAuth Client ID (Web application)
   - Add authorized redirect URI: `https://[YOUR-PROJECT-REF].supabase.co/auth/v1/callback`
   - Copy Client ID and Client Secret to Supabase

3. **Enable Facebook OAuth:**
   - Toggle Facebook on
   - Get credentials from [Facebook Developers](https://developers.facebook.com/)
   - Create new app
   - Add Facebook Login product
   - Add redirect URI: `https://[YOUR-PROJECT-REF].supabase.co/auth/v1/callback`
   - Copy App ID and App Secret to Supabase

4. **Configure URL Settings:**
   - Site URL: `https://your-app.netlify.app` (or your domain)
   - Redirect URLs: Add your app URL

---

## 📦 Step 4: Setup Storage (Optional - for media uploads)

1. Go to **Storage** in Supabase Dashboard
2. Click "New bucket"
3. Name it: `media`
4. Make it **Public**
5. Click "Create bucket"

### Set Storage Policies

Go to **Storage** → **Policies** and add:

```sql
-- Allow authenticated users to upload
CREATE POLICY "Authenticated users can upload media"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'media' AND
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Allow public access to view media
CREATE POLICY "Public can view media"
ON storage.objects FOR SELECT
USING (bucket_id = 'media');

-- Allow users to update their own media
CREATE POLICY "Users can update own media"
ON storage.objects FOR UPDATE
USING (
  bucket_id = 'media' AND
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Allow users to delete their own media
CREATE POLICY "Users can delete own media"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'media' AND
  auth.uid()::text = (storage.foldername(name))[1]
);
```

---

## 🔑 Step 5: Get Your Supabase Credentials

1. In Supabase Dashboard, go to **Settings** → **API**
2. Copy these values:
   - **Project URL**: `https://[project-ref].supabase.co`
   - **Anon Public Key**: `eyJhbGc...` (long string)

---

## 🌐 Step 6: Update Your App

The app should already be configured! Just verify in `/utils/supabase/info.ts`:

```typescript
export const projectId = '[your-project-ref]';
export const publicAnonKey = '[your-anon-key]';
```

---

## ✅ Step 7: Test Your Setup

1. **Start your app** (refresh browser)
2. **Sign up** with Google or Facebook
3. **Check Database:**
   - Go to Supabase → Table Editor → profiles
   - You should see your profile created automatically!
4. **Create a testimony:**
   - Click "Share Testimony"
   - Fill in the form
   - Submit
   - Check Table Editor → testimonies
5. **Create a campaign:**
   - Click "Create Campaign"
   - Fill in details
   - Submit
   - Check Table Editor → campaigns

---

## 🎨 New Features Added

### Testimonies Page:
- ✅ **Media uploads** (photos, videos, audio)
- ✅ **Advanced search** and filtering
- ✅ **Category system** (Salvation, Healing, etc.)
- ✅ **Bookmark testimonies**
- ✅ **Sort by**: Recent, Popular, Trending
- ✅ **Location tagging**
- ✅ **Rich comments** with avatars
- ✅ **Enhanced sharing**

### Campaigns Page:
- ✅ **Campaign categories** (Street Evangelism, Campus Outreach, etc.)
- ✅ **Live progress tracking**
- ✅ **Campaign updates feed**
- ✅ **Prayer requests** system
- ✅ **Notification toggles**
- ✅ **Status tracking** (Upcoming, Active, Completed)
- ✅ **Stats dashboard**
- ✅ **Days remaining countdown**
- ✅ **Detailed campaign views**

---

## 🔧 Troubleshooting

### "Failed to load testimonies"
- Check if tables are created (Step 2)
- Verify RLS policies are set
- Check browser console for errors

### "Authentication error"
- Verify Google/Facebook OAuth is configured
- Check redirect URLs match your app URL
- Clear browser cache and try again

### "Media upload failed"
- Check if storage bucket "media" exists
- Verify storage policies are set
- Storage is optional - app works without it

### "User profile not created"
- Check if trigger function exists
- Verify the trigger is enabled
- Try signing out and back in

---

## 📱 Deploy to Production

1. **Get your Supabase credentials** (Step 5)
2. **Update environment variables** in Netlify/Vercel:
   ```
   VITE_SUPABASE_URL=your-project-url
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```
3. **Update redirect URLs** in Supabase Auth settings
4. **Deploy!**

---

## 🎉 You're All Set!

Your Testify app now has:
- ✅ Fresh Supabase backend
- ✅ Google & Facebook authentication
- ✅ Advanced testimonies with media
- ✅ Enhanced campaigns with updates
- ✅ Real-time collaboration
- ✅ Secure data storage
- ✅ Ready for global deployment

Need help? Check the Supabase docs: https://supabase.com/docs

**"And they overcame him by the blood of the Lamb, and by the word of their testimony..." - Revelation 12:11** 🙏

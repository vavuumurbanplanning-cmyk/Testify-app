# ⚡ Quick Start Guide - Testify App

## What Changed?

✅ **Removed old edge function backend** - No more complex setup!  
✅ **Added Supabase Database** - PostgreSQL tables for robust data storage  
✅ **Enhanced Testimonies** - Media uploads, search, filters, bookmarks  
✅ **Enhanced Campaigns** - Live updates, prayer requests, stats dashboard  
✅ **Ready for fresh Supabase connection** - Easy setup with new account  

---

## 🚀 Get Started in 5 Minutes

### 1. Create Supabase Project (2 min)
- Go to [supabase.com](https://supabase.com)
- Click "New project"
- Name it "Testify"
- Choose region & set password
- Wait for setup

### 2. Run SQL Setup (2 min)
- Open **SQL Editor** in Supabase
- Copy SQL from `SUPABASE_SETUP_GUIDE.md` (Step 2)
- Paste and run each section:
  1. Profiles table
  2. Testimonies table
  3. Campaigns table
  4. Auto-profile function
  5. Indexes
- All done!

### 3. Enable Social Login (1 min)
- Go to **Authentication** → **Providers**
- Enable Google (use your Google OAuth credentials)
- Enable Facebook (use your Facebook App credentials)
- Or skip for now and add later

### 4. Connect App (30 sec)
- The app modal should prompt you to connect
- Or manually update `/utils/supabase/info.ts` with your:
  - Project URL
  - Anon key

### 5. Test! (30 sec)
- Refresh your app
- Sign in with Google/Facebook
- Create a testimony
- Create a campaign
- 🎉 Done!

---

## 📚 Full Documentation

See `SUPABASE_SETUP_GUIDE.md` for:
- Complete SQL setup
- OAuth configuration
- Storage setup for media uploads
- Troubleshooting tips
- Deployment guide

---

## 🎨 New Features Overview

### Testimonies:
- **Media Support**: Upload photos, videos, audio recordings
- **Smart Search**: Find testimonies by keyword, category, or location
- **Filters**: Sort by recent, popular, or trending
- **Bookmarks**: Save testimonies for later
- **Categories**: Salvation, Healing, Provision, Deliverance, etc.
- **Rich Comments**: Threaded discussions with avatars

### Campaigns:
- **Categories**: Street, Campus, Hospital, Prison ministries, etc.
- **Live Updates**: Real-time progress feed from team members
- **Prayer Requests**: Share and see prayer needs
- **Stats Dashboard**: Track active campaigns, participants, souls won
- **Status System**: Upcoming → Active → Completed
- **Notifications**: Get alerts for campaigns you follow
- **Smart Filters**: Search and filter by status, location, etc.

---

## 🔥 Tips

1. **Storage is Optional**: App works without Supabase Storage. Add it later for media uploads.

2. **Test Mode**: Can test without OAuth - just set up tables first.

3. **Bulk Operations**: Use SQL Editor to populate test data quickly.

4. **Row Level Security**: Already configured - users can only edit their own content.

5. **Auto Profiles**: New users get profiles created automatically on first sign-in.

---

## ⚠️ Important Notes

- Old edge function files are no longer used
- All data now stored in PostgreSQL tables
- Much faster and more reliable!
- Easier to query and manage data
- Better for real-time features

---

## 🌍 Ready to Deploy?

1. Set up Supabase (above steps)
2. Deploy to Netlify/Vercel
3. Add environment variables
4. Update OAuth redirect URLs
5. Launch! 🚀

---

## Need Help?

Check `SUPABASE_SETUP_GUIDE.md` for detailed instructions!

**God bless your evangelism efforts! 🙏**

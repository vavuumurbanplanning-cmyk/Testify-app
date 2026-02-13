# Media Upload Setup Guide

## ✅ What's New

Your Testify app now has **full social media functionality** including:

- 📸 **Photo uploads** - Share images with testimonies
- 🎥 **Video uploads** - Upload video testimonies  
- 🎙️ **Audio recordings** - Add audio testimonies
- 💬 **Comments** - Users can comment on testimonies
- ❤️ **Likes** - Like and appreciate testimonies
- 📤 **Sharing** - Share testimonies with others
- 🎨 **Beautiful UI** - Enhanced authentication pages with modern design

---

## 🚨 CRITICAL: Supabase Storage Setup (5 Minutes)

For media uploads to work, you **MUST** create a storage bucket in Supabase.

### Step 1: Create Storage Bucket

1. **Go to Supabase Dashboard**:
   - https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/storage/buckets

2. **Click "New bucket"**

3. **Configure the bucket**:
   - **Name**: `media`
   - **Public bucket**: ✅ **YES** (check this box)
   - **File size limit**: Leave default or set to 50MB
   - **Allowed MIME types**: Leave empty (allows all)

4. **Click "Create bucket"**

### Step 2: Set Storage Policies

After creating the bucket, you need to set up policies:

1. **Click on the `media` bucket** you just created

2. **Go to "Policies" tab**

3. **Click "New Policy"** and add these policies:

#### Policy 1: Allow Public Read
```sql
-- Policy Name: Public Read Access
-- Allowed operation: SELECT
-- Target roles: public

CREATE POLICY "Public Read Access"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'media');
```

#### Policy 2: Allow Authenticated Uploads
```sql
-- Policy Name: Authenticated Upload
-- Allowed operation: INSERT
-- Target roles: authenticated

CREATE POLICY "Authenticated Upload"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'media');
```

#### Policy 3: Allow Users to Delete Their Own Files
```sql
-- Policy Name: User Delete Own Files
-- Allowed operation: DELETE
-- Target roles: authenticated

CREATE POLICY "User Delete Own Files"
ON storage.objects FOR DELETE
TO authenticated
USING (bucket_id = 'media' AND auth.uid()::text = owner);
```

### Alternative: Quick Policy Setup via SQL Editor

1. **Go to SQL Editor**:
   - https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/sql

2. **Run this SQL** (copy and paste exactly):

```sql
-- Create storage bucket (if not exists)
INSERT INTO storage.buckets (id, name, public)
VALUES ('media', 'media', true)
ON CONFLICT (id) DO NOTHING;

-- Allow public read access
CREATE POLICY "Public Read Access"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'media');

-- Allow authenticated users to upload
CREATE POLICY "Authenticated Upload"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'media');

-- Allow users to delete their own files
CREATE POLICY "User Delete Own Files"
ON storage.objects FOR DELETE
TO authenticated
USING (bucket_id = 'media' AND auth.uid()::text = owner);
```

3. **Click "Run"**

---

## 🧪 Testing Media Uploads

After setup:

1. **Sign in to your app**
2. **Go to Testimonies page**
3. **Click "Share Testimony"**
4. **Try uploading**:
   - A photo (JPG, PNG)
   - A video (MP4, MOV)
   - An audio file (MP3, WAV)
5. **Submit the testimony**
6. **Verify the media appears in the feed**

---

## 📁 Supported File Types

### Images
- JPG, JPEG, PNG, GIF, WebP
- Recommended: Under 10MB per image

### Videos
- MP4, MOV, WebM, AVI
- Recommended: Under 50MB per video

### Audio
- MP3, WAV, OGG, M4A
- Recommended: Under 10MB per audio file

---

## 🎨 What's Been Improved

### Authentication Pages
- ✅ Split-screen design with branding
- ✅ Animated gradient background
- ✅ Icons in input fields
- ✅ Improved social login buttons with icons
- ✅ Loading states with spinners
- ✅ Better error messaging
- ✅ Feature cards showcase

### Testimonies Page
- ✅ Social media-style feed
- ✅ Photo/video/audio upload support
- ✅ Media previews in upload dialog
- ✅ Multiple media per testimony
- ✅ Comments system
- ✅ Like functionality
- ✅ Share functionality
- ✅ Real-time updates (30s auto-refresh)
- ✅ User avatars with initials
- ✅ Responsive media grid
- ✅ Video/audio controls

### Profile & Settings Pages
- ✅ Already fully functional
- ✅ Achievement levels
- ✅ Statistics tracking
- ✅ Privacy settings
- ✅ Notification preferences
- ✅ Multi-language support options

---

## 🔧 Troubleshooting

### "Upload failed" error
- **Check**: Storage bucket is created and named exactly `media`
- **Check**: Bucket is set to public
- **Check**: Storage policies are active

### Media not displaying
- **Check**: Bucket is public
- **Check**: Read policy is enabled
- **Check**: Clear browser cache

### "Permission denied" error
- **Check**: User is signed in
- **Check**: Upload policy allows authenticated users
- **Check**: File size is under limits

---

## 🚀 Ready to Deploy!

Once you've set up the storage bucket, your app is **fully ready** for deployment:

1. **Complete storage setup** (above)
2. **Test media uploads locally**
3. **Follow deployment guide** in `DEPLOY_NOW.md`
4. **After deploying**, test uploads on live site

---

## 📞 Need Help?

If you encounter issues:
1. Check Supabase logs: https://supabase.com/dashboard/project/vshbsvsbvroqqyeumjdi/logs
2. Verify bucket settings in Storage section
3. Check browser console for errors
4. Ensure you're using latest code

---

**Your app now has FULL social media capabilities!** 🎉

Users can share testimonies with rich media, interact through comments and likes, and build a vibrant global community of believers.

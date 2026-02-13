# Testify - Deployment Guide

## 🚀 Quick Deploy to Netlify

### Prerequisites
- A Supabase account with a project set up
- A Netlify account
- Git repository (GitHub, GitLab, or Bitbucket)

### Step 1: Push to Git Repository

```bash
git init
git add .
git commit -m "Initial commit: Testify app"
git branch -M main
git remote add origin YOUR_GIT_REPOSITORY_URL
git push -u origin main
```

### Step 2: Connect to Netlify

1. Go to [Netlify](https://app.netlify.com/)
2. Click "Add new site" > "Import an existing project"
3. Choose your Git provider and repository
4. Configure build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Node version**: 18 or higher

### Step 3: Set Environment Variables

The app uses Supabase environment variables that are automatically configured. However, ensure your Supabase project is properly set up.

### Step 4: Configure Supabase

#### SQL Schema Setup

The app uses a KV (Key-Value) store table. Run this SQL in your Supabase SQL Editor:

```sql
CREATE TABLE kv_store_b013cccc (
  key TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);
```

**Important**: This table must be created before the app can function properly.

#### Authentication Setup

1. Go to your Supabase project dashboard
2. Navigate to Authentication > Providers
3. Enable Email authentication
4. Configure OAuth providers (optional):
   - **Google OAuth**: Follow [Google OAuth setup](https://supabase.com/docs/guides/auth/social-login/auth-google)
   - **Facebook OAuth**: Follow [Facebook OAuth setup](https://supabase.com/docs/guides/auth/social-login/auth-facebook)
5. Add your Netlify site URL to the allowed redirect URLs:
   - Go to Authentication > URL Configuration
   - Add: `https://YOUR_SITE_NAME.netlify.app/**`

### Step 5: Deploy

Click "Deploy site" in Netlify. Your app will be live in a few minutes!

## 📱 Features Included

✅ Robust authentication (Email, Google, Facebook)
✅ Testimony sharing and social feed
✅ Soul-winning campaigns with progress tracking
✅ Personal progress tracking and goals
✅ User profiles with achievement badges
✅ Settings page with preferences
✅ Real-time updates (auto-refresh)
✅ Share functionality
✅ Responsive design
✅ PWA-ready (Progressive Web App)
✅ SEO optimized
✅ Global accessibility

## 🔧 Post-Deployment Checklist

- [ ] SQL table created in Supabase
- [ ] Test user registration
- [ ] Test authentication (email, Google, Facebook)
- [ ] Create a test testimony
- [ ] Create a test campaign
- [ ] Add progress entries
- [ ] Test settings page
- [ ] Test on mobile devices
- [ ] Verify SEO meta tags
- [ ] Check performance with Lighthouse

## 🔍 Verifying Supabase Setup

### Check SQL Table
1. Go to Supabase Dashboard
2. Navigate to Table Editor
3. Verify `kv_store_b013cccc` table exists
4. Table should have columns: `key` (text), `value` (jsonb)

### Check Authentication
1. Go to Authentication > Users
2. Verify email provider is enabled
3. Check Site URL and Redirect URLs are correct

## 🌍 Custom Domain (Optional)

1. In Netlify, go to Domain settings
2. Click "Add custom domain"
3. Follow the instructions to configure DNS

## 📊 Analytics (Optional)

To add analytics:
1. Go to Netlify > Site settings > Build & deploy > Post processing
2. Enable Analytics or integrate with Google Analytics

## 🔐 Security Notes

- All authentication is handled securely by Supabase
- Session tokens are stored in browser memory
- HTTPS is enforced by Netlify
- Security headers are configured in netlify.toml

## 🆘 Troubleshooting

### Build Fails
- Check Node version (should be 18+)
- Verify all dependencies in package.json
- Check build logs in Netlify

### Authentication Issues
- Verify Supabase redirect URLs include your Netlify domain
- Check that email authentication is enabled in Supabase
- Ensure OAuth credentials are correctly configured

### API Errors
- **IMPORTANT**: Verify the SQL table `kv_store_b013cccc` exists
- Check that the Edge Functions are deployed
- Review Supabase logs for errors
- Ensure Supabase project is active

### Data Not Saving
- **MOST COMMON ISSUE**: SQL table not created
- Solution: Run the CREATE TABLE command in Supabase SQL Editor
- Verify table exists in Table Editor

## 📝 Notes

- The app uses Supabase KV store for data persistence
- Auto-refresh fetches new data every 30 seconds
- Settings are saved to browser localStorage
- The app works globally - users from any country can access it

## 🎉 You're Ready!

Your Testify app is now live and ready to help believers worldwide connect, share testimonies, and track their soul-winning progress!

---

**"Go ye into all the world, and preach the gospel to every creature." - Mark 16:15**

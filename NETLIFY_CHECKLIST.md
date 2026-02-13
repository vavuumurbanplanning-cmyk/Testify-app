# Testify - Netlify Build & Deployment Checklist

## ✅ Pre-Deployment Checklist

### Code Optimization
- [x] Vite build configuration optimized
- [x] Code splitting configured
- [x] Tree shaking enabled
- [x] Minification enabled
- [x] CSS optimization enabled

### Assets
- [x] Favicon created
- [x] PWA manifest created
- [x] Meta tags for SEO added
- [x] Open Graph tags added
- [x] Twitter card tags added
- [x] Logo loaded from CDN
- [x] Theme color updated to brand (#3B6B8F)

### Configuration Files
- [x] netlify.toml configured
- [x] _redirects for SPA routing (in netlify.toml)
- [x] Security headers configured
- [x] Cache headers for assets
- [x] index.html optimized

### Performance
- [x] Lazy loading implemented
- [x] Auto-refresh optimized (30s interval)
- [x] Local storage for settings
- [x] Efficient state management

### Security
- [x] HTTPS enforced (Netlify default)
- [x] XSS protection headers
- [x] Frame options configured
- [x] Content security configured
- [x] Supabase authentication secure

### Supabase Setup
- [ ] **CRITICAL**: SQL table created (kv_store_b013cccc)
- [ ] Email authentication enabled
- [ ] OAuth providers configured (optional)
- [ ] Redirect URLs added for Netlify domain
- [ ] Edge Functions deployed

## 🚀 Deployment Steps

### 1. Create SQL Table in Supabase

**CRITICAL FIRST STEP** - Run this in Supabase SQL Editor:

```sql
CREATE TABLE kv_store_b013cccc (
  key TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);
```

Verify table creation:
1. Go to Supabase Dashboard > Table Editor
2. Confirm `kv_store_b013cccc` table exists
3. Verify columns: `key` (text), `value` (jsonb)

### 2. Test Locally

```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Test all features:
# - Sign up/Sign in
# - Create testimony
# - Create campaign
# - Add progress
# - Update settings
# - View profile
```

### 3. Build for Production

```bash
npm run build
```

### 4. Test Production Build Locally

```bash
npx vite preview
```

### 5. Push to Git

```bash
git add .
git commit -m "Production ready: Testify app"
git push origin main
```

### 6. Deploy to Netlify

#### Option A: Netlify CLI (Recommended)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Initialize site
netlify init

# Deploy
netlify deploy --prod
```

#### Option B: Netlify Dashboard
1. Go to https://app.netlify.com
2. Click "Add new site" > "Import an existing project"
3. Connect your Git repository
4. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18 or higher
5. Click "Deploy site"

### 7. Configure Supabase Post-Deployment

1. **Add Redirect URLs**:
   - Go to Supabase Dashboard > Authentication > URL Configuration
   - Add: `https://YOUR_SITE.netlify.app/**`
   - Add: `https://YOUR_CUSTOM_DOMAIN.com/**` (if using custom domain)

2. **Enable OAuth Providers** (Optional):
   - Google: https://supabase.com/docs/guides/auth/social-login/auth-google
   - Facebook: https://supabase.com/docs/guides/auth/social-login/auth-facebook
   - Add OAuth redirect URLs in provider settings

3. **Verify Edge Functions**:
   - Check all endpoints are accessible
   - Review Supabase logs for any errors

### 8. Post-Deployment Testing

Test the following on your live site:

#### Authentication
- [ ] Home page loads correctly
- [ ] Sign up with email works
- [ ] Sign in with email works
- [ ] Google OAuth works (if configured)
- [ ] Facebook OAuth works (if configured)
- [ ] Sign out works

#### Testimonies
- [ ] Create testimony works
- [ ] View testimonies works
- [ ] Like testimony works
- [ ] Testimonies auto-refresh

#### Campaigns
- [ ] Create campaign works
- [ ] Join campaign works
- [ ] Add campaign progress works
- [ ] Share campaign works
- [ ] View campaign details

#### Progress
- [ ] Add personal progress works
- [ ] View progress history works
- [ ] Charts display correctly
- [ ] Goal setting works

#### Profile
- [ ] View profile works
- [ ] Edit profile works
- [ ] Achievement badges display
- [ ] Stats update correctly

#### Settings
- [ ] Settings page loads
- [ ] Preferences save correctly
- [ ] Notifications toggle works
- [ ] Language/timezone changes work

#### General
- [ ] Mobile responsive design works
- [ ] All pages load quickly
- [ ] No console errors
- [ ] PWA install prompt appears (on mobile)
- [ ] Logo displays correctly
- [ ] Brand colors applied throughout

## 🔍 Critical SQL Check

### Before Testing the App

1. **Open Supabase Dashboard**
2. **Go to SQL Editor**
3. **Run this query to verify table:**
   ```sql
   SELECT * FROM kv_store_b013cccc LIMIT 1;
   ```
4. **Expected result**: Empty table or data (no error)
5. **If error**: Table doesn't exist - run CREATE TABLE command

### Common SQL Issues

**Error: "relation kv_store_b013cccc does not exist"**
- **Cause**: Table not created
- **Fix**: Run CREATE TABLE command in SQL Editor

**Error: "permission denied for table kv_store_b013cccc"**
- **Cause**: Row Level Security (RLS) policies
- **Fix**: Ensure service role key is being used or disable RLS for this table

## 🔍 Troubleshooting

### Build Fails
**Issue**: Build command fails
**Solution**:
- Check Node version: `node --version` (should be 18+)
- Clear node_modules: `rm -rf node_modules && npm install`
- Check for TypeScript errors: `npm run build`
- Review Netlify build logs

### 404 on Refresh
**Issue**: Page shows 404 when refreshing
**Solution**:
- Verify netlify.toml has correct redirects
- Check that _redirects rule exists: `/* /index.html 200`

### Authentication Not Working
**Issue**: Can't sign up or sign in
**Solution**:
- Verify Supabase URL is correct
- Check redirect URLs include your Netlify domain
- Enable email authentication in Supabase
- Check browser console for errors

### OAuth Not Working
**Issue**: Google/Facebook login fails
**Solution**:
- Configure OAuth providers in Supabase
- Add correct redirect URLs
- Verify OAuth credentials
- Follow provider-specific setup guides

### API Errors / Data Not Saving
**Issue**: Data not loading or saving
**Solution**:
- **FIRST**: Verify SQL table exists (most common issue)
- Check Supabase project is active
- Verify Edge Functions are deployed
- Check Supabase function logs
- Ensure authentication token is valid

### Performance Issues
**Issue**: Slow loading
**Solution**:
- Check Netlify build logs for warnings
- Verify asset caching is working
- Use Lighthouse to identify bottlenecks
- Check network tab in browser DevTools

## 📊 Post-Deployment Optimization

### Performance Monitoring
```bash
# Run Lighthouse audit
npx lighthouse https://your-site.netlify.app --view

# Check bundle size
npm run build
# Review dist/ folder size
```

### Analytics Setup (Optional)
1. Netlify Analytics
   - Enable in Site settings > Analytics
2. Google Analytics
   - Add GA4 tracking code to index.html

### Custom Domain (Optional)
1. In Netlify: Domain settings > Add custom domain
2. Configure DNS records
3. Wait for SSL certificate provisioning
4. Update Supabase redirect URLs

## 🎉 Launch Checklist

### Critical Requirements
- [ ] **SQL table created in Supabase**
- [ ] App deployed successfully
- [ ] Authentication working
- [ ] Supabase redirect URLs configured
- [ ] No console errors

### Quality Checks
- [ ] All features tested and working
- [ ] Mobile responsive
- [ ] Fast loading times (< 3s)
- [ ] SEO optimized
- [ ] Security headers active
- [ ] Logo displays correctly
- [ ] Brand colors consistent

### Documentation
- [ ] Documentation updated
- [ ] README updated with live URL
- [ ] Deployment notes added

## 🌐 Live Site URL

After deployment, your app will be available at:
```
https://YOUR_SITE_NAME.netlify.app
```

Update this in:
- README.md
- Supabase redirect URLs
- Social media links
- Documentation

## 📋 Final Deployment Summary

### What's Ready
✅ App fully built and optimized
✅ Supabase connected
✅ Logo loaded from CDN
✅ Brand colors applied
✅ Netlify configuration complete
✅ Security headers configured
✅ PWA manifest ready
✅ SEO meta tags set

### What You Need to Do
1. ⚠️ **Create SQL table in Supabase** (CRITICAL)
2. Push code to Git repository
3. Connect repository to Netlify
4. Configure Supabase redirect URLs
5. Test all features on live site

---

**Your Testify app is ready to reach the world for Christ! 🙏**

"Go ye into all the world, and preach the gospel to every creature." - Mark 16:15

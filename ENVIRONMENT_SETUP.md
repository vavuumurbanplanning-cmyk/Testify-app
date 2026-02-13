# Environment Setup Guide

## 🔧 Local Development Setup

### Prerequisites
- Node.js 18+ ([Download](https://nodejs.org/))
- npm or pnpm
- Git
- A Supabase account ([Sign up](https://supabase.com))

### Installation Steps

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd soul-winners
```

2. **Install dependencies**
```bash
npm install
# or
pnpm install
```

3. **Start development server**
```bash
npm run dev
```

The app will open at `http://localhost:5173`

### No Environment Variables Needed!

This app uses Supabase's automatic configuration. The environment variables are already set up in your Supabase project and don't need to be configured locally.

## 🌐 Production Setup (Netlify)

### Build Command
```bash
npm run build
```

### Publish Directory
```
dist
```

### Node Version
```
18
```

## 🔐 Supabase Configuration

### Required Steps After Deployment:

1. **Go to Supabase Dashboard**
   - Navigate to your project
   - Go to **Authentication** → **URL Configuration**

2. **Add Redirect URLs**
   ```
   http://localhost:5173/**
   https://your-site.netlify.app/**
   ```

3. **Enable Authentication Methods**
   - Go to **Authentication** → **Providers**
   - Enable **Email**
   - Optionally enable **Google** and **Facebook**

### OAuth Configuration (Optional)

#### Google OAuth
1. Follow [Google Setup Guide](https://supabase.com/docs/guides/auth/social-login/auth-google)
2. Get Client ID and Client Secret from Google Cloud Console
3. Add to Supabase → Authentication → Providers → Google
4. Authorized redirect URI: `https://YOUR_PROJECT.supabase.co/auth/v1/callback`

#### Facebook OAuth
1. Follow [Facebook Setup Guide](https://supabase.com/docs/guides/auth/social-login/auth-facebook)
2. Get App ID and App Secret from Facebook Developers
3. Add to Supabase → Authentication → Providers → Facebook
4. Valid OAuth Redirect URI: `https://YOUR_PROJECT.supabase.co/auth/v1/callback`

## 📱 Development Tips

### Hot Reload
The app uses Vite's hot module replacement. Changes are reflected instantly.

### Debug Mode
Open browser DevTools (F12) to see:
- Console logs
- Network requests
- Application state

### Test Authentication
1. Sign up with a test email
2. Check Supabase dashboard → Authentication → Users
3. Verify user was created

### Test API Endpoints
Use the browser DevTools Network tab to inspect API calls.

## 🧪 Testing Locally

### Test Checklist:
- [ ] Sign up works
- [ ] Sign in works
- [ ] Create testimony
- [ ] View testimonies
- [ ] Like testimony
- [ ] Create campaign
- [ ] Join campaign
- [ ] Add campaign progress
- [ ] Share campaign
- [ ] Log personal progress
- [ ] Update profile
- [ ] Save settings
- [ ] Sign out

### Common Issues:

**Issue: Can't sign up**
- Check browser console for errors
- Verify Supabase is accessible
- Check that email auth is enabled in Supabase

**Issue: API calls fail**
- Check Supabase project is active
- Verify Edge Functions are deployed
- Check network tab for error details

**Issue: OAuth not working**
- Ensure OAuth providers are configured
- Check redirect URLs are correct
- Verify OAuth credentials

## 📊 Build for Production

### Test production build locally:
```bash
npm run build
npm run preview
```

Visit `http://localhost:4173` to test the production build.

### Build Output
- Location: `dist/` folder
- Contains optimized HTML, CSS, JS, and assets
- Ready to deploy to any static host

## 🚀 Deployment Platforms

### Netlify (Recommended)
- Automatic builds on git push
- Free SSL certificates
- Global CDN
- Instant rollbacks
- Build previews

### Other Platforms
The app also works on:
- Vercel
- Cloudflare Pages
- GitHub Pages
- AWS S3 + CloudFront
- Any static hosting

## 🔄 Continuous Deployment

Once connected to Git:
1. Push to main branch
2. Netlify auto-builds
3. Site updates automatically
4. Takes 2-3 minutes

## 📦 Dependencies Management

### Update dependencies:
```bash
npm update
```

### Check for outdated packages:
```bash
npm outdated
```

### Audit for security issues:
```bash
npm audit
```

## 🐛 Debugging

### Enable verbose logging:
- Open browser console (F12)
- Look for error messages
- Check Network tab for failed requests

### Supabase Debugging:
- Go to Supabase Dashboard
- Check Logs section
- View API logs
- Check Function logs

### Common Error Messages:

**"Failed to fetch"**
- Network issue or Supabase down
- Check internet connection
- Verify Supabase status

**"Unauthorized"**
- Session expired or invalid token
- Sign out and sign in again
- Clear browser cache

**"Failed to create user"**
- Email already exists
- Invalid email format
- Supabase auth not configured

## 💡 Performance Tips

1. **Use production build for testing**
   ```bash
   npm run build && npm run preview
   ```

2. **Monitor bundle size**
   - Check `dist/` folder size
   - Should be < 1MB total

3. **Check Lighthouse scores**
   ```bash
   npx lighthouse http://localhost:4173 --view
   ```

4. **Optimize images**
   - Use WebP format
   - Compress images
   - Lazy load images

## 🔐 Security Best Practices

1. **Never commit**:
   - API keys (but this app doesn't need them!)
   - Passwords
   - Secrets

2. **Use HTTPS**:
   - Always in production
   - Netlify provides free SSL

3. **Keep dependencies updated**:
   ```bash
   npm update
   npm audit fix
   ```

## 📝 Additional Resources

- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
- [Supabase Documentation](https://supabase.com/docs)
- [Netlify Documentation](https://docs.netlify.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)

## 🆘 Getting Help

1. Check documentation files
2. Review browser console errors
3. Check Supabase logs
4. Search GitHub issues
5. Ask in Supabase Discord
6. Post on Stack Overflow

## ✅ Pre-Launch Checklist

- [ ] App runs locally without errors
- [ ] All features tested
- [ ] Production build works
- [ ] No console errors
- [ ] Lighthouse score > 90
- [ ] Mobile responsive
- [ ] Supabase configured
- [ ] Git repository ready
- [ ] README updated

---

**You're ready to deploy! 🚀**

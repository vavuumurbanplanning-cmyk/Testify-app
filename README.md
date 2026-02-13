# Testify 🙏✝️

A global platform for believers to share testimonies, organize soul-winning campaigns, and track evangelism progress.

## 🚀 Quick Deploy

**Ready to deploy?** See: [`DEPLOY_NOW.md`](/DEPLOY_NOW.md) for a 15-minute deployment guide!

**Status**: ✅ **100% Ready for Netlify Deployment**

⚠️ **Required**: Create SQL table in Supabase before first use (15 seconds) - See [`SUPABASE_SQL_SETUP.md`](/SUPABASE_SQL_SETUP.md)

---

## 🌟 Features

### 🔐 Authentication
- Email/Password authentication
- Google OAuth integration
- Facebook OAuth integration
- Secure session management with Supabase

### 💬 Testimonies
- Share testimonies about what God has done
- Read testimonies from believers worldwide
- Like and engage with testimonies
- Real-time updates (auto-refresh every 30 seconds)
- Social media-style feed

### 🎯 Campaigns
- Create soul-winning campaigns
- Join campaigns from around the world
- Track campaign progress with visual indicators
- Share campaigns with others
- See participant counts and dates
- Time stamps showing when campaigns were created
- Location-based campaigns

### 📊 Progress Tracking
- Log souls won for Christ
- Track personal evangelism efforts
- Set and monitor goals
- View progress history with charts
- Track win streaks
- Monitor monthly/yearly statistics

### 👤 User Profiles
- Extended profile information (bio, location, phone, website)
- Cover banner with brand gradient
- Activity statistics dashboard
- Achievement badge system (5 levels)
- Quick action menu
- Fully editable inline
- Profile sharing

### ⚙️ Settings
- Notification preferences
- Privacy controls
- Language selection (5 languages)
- Timezone configuration
- Email digest options
- Account management

### 🎨 Branding
- Professional logo prominently displayed
  - Welcome page: 160px (extra large)
  - Header: 56px
  - Footer: 48px
- Brand colors throughout:
  - Primary: #3B6B8F (Teal Blue)
  - Accent: #8B2635 (Maroon Red)
- Consistent design system
- Responsive on all devices

---

## 🛠️ Tech Stack

- **Frontend**: React 18.3.1 with TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: Radix UI + shadcn/ui
- **Authentication**: Supabase Auth
- **Backend**: Supabase Edge Functions (Deno)
- **Database**: Supabase KV Store
- **Icons**: Lucide React
- **Date Handling**: date-fns
- **Notifications**: Sonner
- **Build Tool**: Vite 6.3.5
- **Deployment**: Netlify

---

## 📚 Documentation

### Deployment
- **[Quick Deploy Guide](DEPLOY_NOW.md)** - Deploy in 15 minutes
- **[Deployment Readiness Report](DEPLOYMENT_READINESS.md)** - Complete status check
- **[Deployment Guide](DEPLOYMENT.md)** - Detailed deployment instructions
- **[Netlify Checklist](NETLIFY_CHECKLIST.md)** - Comprehensive checklist
- **[Supabase SQL Setup](SUPABASE_SQL_SETUP.md)** - Database setup guide

### Development
- **[Architecture](ARCHITECTURE.md)** - System architecture overview
- **[Latest Updates](LATEST_UPDATES.md)** - Recent changes and features
- **[Logo & Branding](LOGO_AND_BRANDING.md)** - Brand guidelines

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18 or higher
- npm or pnpm
- Supabase account
- Netlify account (for deployment)

### Local Development

1. **Clone the repository**
   ```bash
   git clone YOUR_REPOSITORY_URL
   cd testify
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
npm run build
```

Output will be in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

---

## 📦 Deployment

### Quick Deploy (Recommended)

Follow the **[Quick Deploy Guide](DEPLOY_NOW.md)** for step-by-step instructions.

### Manual Steps

1. **Create SQL Table in Supabase** (CRITICAL)
   ```sql
   CREATE TABLE kv_store_b013cccc (
     key TEXT NOT NULL PRIMARY KEY,
     value JSONB NOT NULL
   );
   ```

2. **Push to Git**
   ```bash
   git push origin main
   ```

3. **Deploy to Netlify**
   - Build command: `npm run build`
   - Publish directory: `dist`

4. **Configure Supabase**
   - Add Netlify URL to redirect URLs
   - Enable authentication providers

See full details in [`DEPLOYMENT.md`](DEPLOYMENT.md)

---

## 🔧 Configuration

### Supabase
- **Project ID**: dexivqemmmtglamilpbs
- **Connection**: Auto-configured via `/utils/supabase/info.tsx`
- **Table**: kv_store_b013cccc (must be created manually)

### Netlify
- **Build Settings**: Configured in `netlify.toml`
- **Redirects**: SPA routing enabled
- **Headers**: Security headers configured
- **Caching**: Asset optimization enabled

### Environment
- No environment variables needed
- Supabase credentials embedded in code
- Safe for public repositories (using public anon key)

---

## 🌍 Global Accessibility

Testify is designed for worldwide use:

✅ **Multi-Language Support**
- English, Spanish, French, Portuguese, Mandarin

✅ **Timezone Support**
- 10+ timezone options
- Automatic time conversion

✅ **Responsive Design**
- Mobile-first approach
- Works on all devices
- Touch-optimized

✅ **Performance**
- Fast loading worldwide
- CDN-delivered assets
- Optimized bundles

---

## 🎯 Key Features Explained

### Testimonies Page
A social media-style feed where believers share what God has done:
- Create testimonies with title and description
- Like testimonies from others
- Auto-refresh every 30 seconds
- Clean, engaging interface

### Campaigns Page
Organize and track soul-winning efforts:
- Create campaigns with goals and locations
- Join existing campaigns
- Track participant progress
- Share campaigns with others
- View timestamps and statistics

### Progress Page
Personal evangelism tracking:
- Log souls won
- Set and track goals
- View progress charts
- Monitor streaks
- Historical data analysis

### Profile Page
Comprehensive user profiles:
- Bio, location, contact info
- Activity statistics (4 key metrics)
- Achievement system (5 levels)
- Quick action buttons
- Inline editing

### Settings Page
Full control over preferences:
- Notification settings
- Privacy controls
- Language/timezone selection
- Email digest options
- Account information

---

## 🔐 Security

### Authentication
- Supabase handles all authentication
- Secure session management
- OAuth provider integration
- Email verification

### Data Protection
- HTTPS enforced by Netlify
- Security headers configured
- XSS protection enabled
- Content Security Policy

### Privacy
- User data stored in Supabase
- Privacy controls in settings
- Public/private profile options
- Secure API endpoints

---

## 📊 Performance

### Build Optimization
- Code splitting by route
- Tree shaking enabled
- CSS minification
- Asset optimization

### Runtime Performance
- Lazy loading
- Efficient state management
- Optimized re-renders
- Local storage caching

### Bundle Size
- JavaScript: ~500KB (gzipped)
- CSS: ~50KB (gzipped)
- Total initial load: ~550KB

### Expected Metrics
- First Load: 1-2 seconds
- Time to Interactive: < 3 seconds
- Lighthouse Score: 90+

---

## 🎨 Design System

### Colors
- **Primary Teal**: #3B6B8F
- **Accent Maroon**: #8B2635
- **Backgrounds**: Soft gradients
- **Text**: Dark gray on light backgrounds

### Logo
- **URL**: https://i.ibb.co/zVq6YnNT/testify-logo.png
- **Welcome Page**: 160px height (extra prominent)
- **Header**: 56px height
- **Footer**: 48px height

### Typography
- Default system fonts
- Responsive sizing
- Clear hierarchy
- Readable line heights

### Components
- Radix UI primitives
- shadcn/ui styling
- Consistent spacing
- Accessible design

---

## 🆘 Troubleshooting

### App Not Loading
- Check browser console for errors
- Verify Supabase connection
- Ensure SQL table exists

### Authentication Issues
- Verify redirect URLs in Supabase
- Check email provider is enabled
- Review Supabase auth logs

### Data Not Saving
- **Most Common**: SQL table not created
- Solution: Run CREATE TABLE command
- Verify table in Supabase dashboard

### Build Errors
- Check Node version (18+)
- Clear node_modules and reinstall
- Review build logs

---

## 📱 Progressive Web App (PWA)

Testify is PWA-ready:

✅ **Manifest**: `/public/manifest.json`
✅ **Icons**: 192x192 and 512x512
✅ **Theme Color**: #3B6B8F
✅ **Standalone Mode**: Full-screen on mobile
✅ **Installable**: Add to home screen

---

## 🤝 Contributing

This is a ministry project designed to help believers worldwide. Suggestions and improvements are welcome!

### Development Workflow
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Code Standards
- TypeScript for type safety
- Tailwind for styling
- Component-based architecture
- Clear, readable code

---

## 📜 License

This project is built for the glory of God and the advancement of His kingdom. Use it freely to spread the Gospel!

---

## 🙏 Mission

**"Go ye into all the world, and preach the gospel to every creature." - Mark 16:15**

Testify exists to:
- **Encourage** believers through shared testimonies
- **Organize** coordinated evangelism efforts
- **Track** progress in soul-winning
- **Connect** the global body of Christ
- **Glorify** God through technology

---

## 📞 Support

### Documentation
- All guides are in the root directory
- Start with `DEPLOY_NOW.md` for quick deployment
- See `DEPLOYMENT_READINESS.md` for status check

### External Resources
- [Supabase Documentation](https://supabase.com/docs)
- [Netlify Documentation](https://docs.netlify.com)
- [React Documentation](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)

---

## 🎉 Ready to Deploy?

Your Testify app is **100% ready** for deployment!

**Next Steps**:
1. Review: [`DEPLOYMENT_READINESS.md`](DEPLOYMENT_READINESS.md)
2. Setup SQL: [`SUPABASE_SQL_SETUP.md`](SUPABASE_SQL_SETUP.md)
3. Deploy: [`DEPLOY_NOW.md`](DEPLOY_NOW.md)

**Time to Live**: ~15 minutes

---

## 🌟 Built With

- ❤️ Love for Christ
- 🙏 Prayer and dedication
- 💻 Modern web technologies
- 🌍 Vision for global impact

---

**Testify - Empowering believers worldwide to share their faith**

*May this platform help reach souls for Christ around the world!* 🙏✝️
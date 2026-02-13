# Soul Winners - App Architecture

## 🏗️ Application Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              React Frontend (SPA)                   │   │
│  │                                                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐ │   │
│  │  │   Auth   │ │Testimonies│ │Campaigns │ │ More │ │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────┘ │   │
│  │                                                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐          │   │
│  │  │ Progress │ │ Profile  │ │ Settings │          │   │
│  │  └──────────┘ └──────────┘ └──────────┘          │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕ (HTTPS/REST API)
┌─────────────────────────────────────────────────────────────┐
│                    SUPABASE BACKEND                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Authentication Layer                   │   │
│  │  • Email/Password                                   │   │
│  │  • Google OAuth                                     │   │
│  │  • Facebook OAuth                                   │   │
│  │  • Session Management                               │   │
│  └─────────────────────────────────────────────────────┘   │
│                            ↕                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Edge Functions (API)                   │   │
│  │  • User Management                                  │   │
│  │  • Testimonies CRUD                                 │   │
│  │  • Campaigns CRUD                                   │   │
│  │  • Progress Tracking                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                            ↕                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              KV Store (Database)                    │   │
│  │  • Users                                            │   │
│  │  • Testimonies                                      │   │
│  │  • Campaigns                                        │   │
│  │  • Progress Entries                                 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Data Flow

```
┌──────────┐      ┌──────────┐      ┌──────────┐      ┌──────────┐
│  User    │─────>│ Frontend │─────>│   API    │─────>│   KV     │
│ Browser  │<─────│  React   │<─────│Functions │<─────│  Store   │
└──────────┘      └──────────┘      └──────────┘      └──────────┘
                        │
                        ↓
                  ┌──────────┐
                  │  Local   │
                  │ Storage  │
                  └──────────┘
                  (Settings)
```

## 🔐 Authentication Flow

```
┌─────────┐
│  User   │
└────┬────┘
     │
     ↓
┌────────────────┐
│  Auth Page     │
│  • Email       │──────┐
│  • Google      │      │
│  • Facebook    │      │
└────────────────┘      │
                        ↓
                  ┌──────────────┐
                  │  Supabase    │
                  │  Auth        │
                  └──────┬───────┘
                         │
                         ↓ (Access Token)
                  ┌──────────────┐
                  │  Main App    │
                  │  Dashboard   │
                  └──────────────┘
```

## 📱 Page Structure

```
App.tsx (Main Container)
│
├─ AuthPage.tsx (Login/Signup)
│
└─ Authenticated App
   │
   ├─ Header (Navigation)
   │
   ├─ Tabs (Main Navigation)
   │  │
   │  ├─ TestimoniesPage.tsx
   │  │  ├─ Create Testimony Dialog
   │  │  ├─ Testimony Feed
   │  │  └─ Like/Refresh Actions
   │  │
   │  ├─ CampaignsPage.tsx
   │  │  ├─ Create Campaign Dialog
   │  │  ├─ Campaign Cards
   │  │  ├─ Join/Share Actions
   │  │  └─ Progress Dialog
   │  │
   │  ├─ ProgressPage.tsx
   │  │  ├─ Stats Dashboard
   │  │  ├─ Add Progress Dialog
   │  │  └─ Progress History
   │  │
   │  ├─ ProfilePage.tsx
   │  │  ├─ User Info
   │  │  ├─ Statistics
   │  │  ├─ Achievement Badges
   │  │  └─ Edit Profile
   │  │
   │  └─ SettingsPage.tsx
   │     ├─ Account Info
   │     ├─ Notifications
   │     ├─ Privacy
   │     └─ Preferences
   │
   └─ Footer
```

## 🗂️ Data Models

### User
```typescript
{
  id: string
  email: string
  name: string
  soulWinningGoal: number
  soulsSaved: number
  createdAt: string
}
```

### Testimony
```typescript
{
  id: string
  userId: string
  userName: string
  title: string
  content: string
  createdAt: string
  likes: number
}
```

### Campaign
```typescript
{
  id: string
  userId: string
  userName: string
  title: string
  description: string
  targetSouls: number
  currentSouls: number
  startDate: string
  endDate: string
  location: string
  participants: string[]
  createdAt: string
}
```

### Progress Entry
```typescript
{
  id: string
  userId: string
  soulsWon: number
  notes: string
  date: string
  createdAt: string
}
```

## 🔄 Real-time Updates

```
┌─────────────┐
│   User A    │ ← Creates Testimony
└──────┬──────┘
       │
       ↓
┌──────────────┐
│  Supabase    │
│  KV Store    │
└──────┬───────┘
       │
       ↓ (Auto-refresh every 30s)
┌─────────────────────────┐
│  User B, C, D...        │ ← See new testimony
│  (All other users)      │
└─────────────────────────┘
```

## 🚀 Deployment Architecture

```
┌─────────────┐
│   GitHub    │
│ Repository  │
└──────┬──────┘
       │ (Git Push)
       ↓
┌─────────────┐
│   Netlify   │
│   CI/CD     │
└──────┬──────┘
       │ (Build)
       ↓
┌─────────────┐
│   Netlify   │
│   CDN       │ ← Users access here
└─────────────┘
       ↕ (API Calls)
┌─────────────┐
│  Supabase   │
│  Backend    │
└─────────────┘
```

## 🛡️ Security Layers

```
1. HTTPS (Transport Security)
   ↓
2. Netlify Security Headers
   ↓
3. Supabase Authentication
   ↓
4. Row Level Security (RLS)
   ↓
5. Access Token Validation
   ↓
6. Authorized Access to Data
```

## 📦 Component Hierarchy

```
App
├── AuthPage
│   ├── SignIn Form
│   ├── SignUp Form
│   └── OAuth Buttons
│
└── Main Dashboard
    ├── Header
    │   ├── Logo
    │   ├── Settings Button
    │   └── Profile Button
    │
    ├── Navigation Tabs
    │
    ├── Page Content
    │   ├── Cards
    │   ├── Dialogs
    │   ├── Forms
    │   └── Lists
    │
    └── Footer
        └── Scripture & Copyright
```

## 🎯 Key Features Flow

### Sharing a Testimony
```
User → Click "Share Testimony"
     → Fill Form (Title + Content)
     → Submit
     → API Call → Create in DB
     → Refresh Feed
     → Other Users See It (on next refresh)
```

### Creating a Campaign
```
User → Click "Create Campaign"
     → Fill Form (Details + Dates + Location)
     → Submit
     → API Call → Create in DB
     → Add User as Participant
     → Show in Campaign Feed
     → Others Can Join
```

### Tracking Progress
```
User → Click "Add Progress"
     → Enter Souls Won + Notes
     → Submit
     → API Call → Create Entry
     → Update User Total
     → Show in History
     → Update Statistics
```

## 🌐 Global Reach

```
┌─────────────────────────────────────┐
│        Soul Winners App             │
│                                     │
│  Users from Any Country Can:        │
│  • Sign Up                          │
│  • Share Testimonies                │
│  • Create Campaigns                 │
│  • Track Progress                   │
│  • Connect with Others              │
│                                     │
│  Multi-language Support:            │
│  • English, Spanish, French         │
│  • Portuguese, Chinese              │
│                                     │
│  Timezone Support:                  │
│  • 10+ timezone options             │
│                                     │
└─────────────────────────────────────┘
```

---

This architecture enables:
✅ Scalability
✅ Security
✅ Global Access
✅ Real-time Updates
✅ Fast Performance
✅ Easy Maintenance

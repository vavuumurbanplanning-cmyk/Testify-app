# Testify Logo & Branding Guide

## 🎨 Logo Implementation

### Logo URL
```
https://i.ibb.co/zVq6YnNT/testify-logo.png
```

### Logo Sizes Across the App

#### Header (Navigation)
- **Size**: `h-14` (56px height)
- **Width**: Auto-scaled to maintain aspect ratio
- **Location**: Top-left of sticky header
- **Purpose**: Main brand identity, always visible when scrolling

#### Authentication Page
- **Size**: `h-40` (160px height) - **Extra large and evident**
- **Width**: Auto-scaled to maintain aspect ratio
- **Location**: Center of page, above login form
- **Effect**: Drop shadow for depth (`drop-shadow-lg`)
- **Purpose**: Bold, unmissable branding for maximum first impression

#### Footer
- **Size**: `h-12` (48px height)
- **Width**: Auto-scaled to maintain aspect ratio
- **Location**: Center of footer section
- **Opacity**: 75% for subtle branding

### Implementation Code

```tsx
// Constants file (both App.tsx and AuthPage.tsx)
const LOGO_URL = 'https://i.ibb.co/zVq6YnNT/testify-logo.png';

// Header usage
<img src={LOGO_URL} alt="Testify Logo" className="h-14 w-auto" />

// Auth page usage
<img src={LOGO_URL} alt="Testify Logo" className="h-40 w-auto drop-shadow-lg" />

// Footer usage
<img src={LOGO_URL} alt="Testify Logo" className="h-12 w-auto" />
```

## 🎨 Brand Color Palette

### Primary Colors

#### Teal Blue
- **Hex**: `#3B6B8F`
- **Usage**: Primary actions, active states, main CTAs
- **Examples**: 
  - Active navigation tabs
  - Primary buttons
  - Focus states on inputs
  - Profile banners

#### Maroon Red
- **Hex**: `#8B2635`
- **Usage**: Accents, hover states, important metrics
- **Examples**:
  - Button hover states
  - Important statistics
  - Call-to-action accents

### Secondary Colors

#### Light Teal
- **Hex**: `#2C5F7F`
- **Usage**: Gradient transitions, subtle backgrounds

#### Soft Blue-Gray
- **Hex**: `#E8F4F8`
- **Usage**: Page backgrounds, gradient starts

#### Neutral Gray
- **Hex**: `#F0F4F7`
- **Usage**: Card backgrounds, neutral sections

#### Light Gray
- **Hex**: `#E8E8EA`
- **Usage**: Borders, dividers, subtle backgrounds

## 🎨 Color Applications

### Buttons
```tsx
// Primary button
className="bg-[#3B6B8F] hover:bg-[#8B2635]"

// Outline button with hover
className="hover:bg-[#3B6B8F] hover:text-white"
```

### Navigation Tabs
```tsx
// Active tab state
className="data-[state=active]:bg-[#3B6B8F] data-[state=active]:text-white"
```

### Form Inputs
```tsx
// Focus state
className="focus:border-[#3B6B8F] focus:ring-[#3B6B8F]"
```

### Profile Elements
```tsx
// Avatar background
className="bg-[#8B2635] text-white"

// Stat card colors
className="text-[#8B2635]" // Souls Won
className="text-[#3B6B8F]" // Current Goal
```

### Gradients

#### Cover Banner
```tsx
className="bg-gradient-to-r from-[#8B2635] via-[#3B6B8F] to-[#2C5F7F]"
```

#### Auth Page Background
```tsx
className="bg-gradient-to-br from-[#E8F4F8] via-[#F0F4F7] to-[#E8E8EA]"
```

## 📐 Layout Guidelines

### Header
- **Height**: 80px (`h-20`)
- **Background**: White with subtle shadow
- **Border**: Bottom border for separation
- **Sticky**: Yes (always visible on scroll)

### Logo Spacing
- **Padding**: Consistent 16px on all sides
- **Alignment**: Left-aligned in header, center-aligned elsewhere
- **Clearance**: Minimum 24px from other elements

### Color Contrast
- **Text on Teal**: White text for readability
- **Text on Maroon**: White text for readability
- **Text on Light Backgrounds**: Dark gray (#374151)

## 🎯 Brand Usage Rules

### Logo
✅ **DO:**
- Use the logo at specified sizes
- Maintain aspect ratio
- Ensure sufficient white space around logo
- Use on clean backgrounds
- Keep logo crisp and clear

❌ **DON'T:**
- Distort or stretch the logo
- Change logo colors
- Add effects or filters
- Place on busy backgrounds
- Use pixelated or low-res versions

### Colors
✅ **DO:**
- Use exact hex codes provided
- Apply colors consistently across the app
- Use teal for primary actions
- Use maroon for accents and hover states

❌ **DON'T:**
- Create new color variations
- Mix with incompatible colors
- Override brand colors without reason

## 🌐 Responsive Considerations

### Mobile (< 640px)
- Logo remains visible in header
- Slightly smaller logo acceptable (h-12)
- Maintain brand colors
- Stack elements vertically

### Tablet (640px - 1024px)
- Standard logo sizes
- Full navigation visible
- All brand elements present

### Desktop (> 1024px)
- Optimal logo visibility
- Full brand experience
- All hover states active
- Enhanced spacing

## 📱 PWA Integration

### Manifest Colors
```json
{
  "theme_color": "#3B6B8F",
  "background_color": "#ffffff"
}
```

### Meta Tags
```html
<meta name="theme-color" content="#3B6B8F">
```

## 🚀 Implementation Checklist

### Logo Integration
- ✅ Header logo (56px)
- ✅ Auth page logo (160px) - **Extra large and evident**
- ✅ Footer logo (48px)
- ✅ Drop shadow effect on auth page
- ✅ Alt text for accessibility
- ✅ Auto-scaling width
- ✅ External CDN URL

### Brand Colors
- ✅ Primary teal (#3B6B8F)
- ✅ Accent maroon (#8B2635)
- ✅ Gradient backgrounds
- ✅ Button styles
- ✅ Tab active states
- ✅ Form focus states
- ✅ Hover effects

### Consistency
- ✅ All pages use brand colors
- ✅ Logo visible on every page
- ✅ Consistent spacing
- ✅ Unified design language
- ✅ Professional appearance

## 🎨 Design Philosophy

### Mission-Driven Design
The Testify brand reflects:
- **Trustworthy**: Professional teal conveys reliability
- **Passionate**: Maroon red shows zeal for the Gospel
- **Global**: Clean design transcends cultures
- **Accessible**: Clear, readable, easy to use
- **Purposeful**: Every element serves the mission

### Visual Hierarchy
1. **Logo**: Immediate brand recognition
2. **Primary Actions**: Teal buttons draw attention
3. **Content**: Clean white cards with clear typography
4. **Accents**: Maroon highlights important elements
5. **Backgrounds**: Soft gradients provide warmth

## 📚 References

### Color Inspiration
The color palette is derived from the logo design:
- Teal represents faith and trust
- Maroon represents passion and sacrifice
- Light backgrounds represent clarity and hope

### Typography Harmony
Colors complement the default typography:
- Headers: Dark gray on light backgrounds
- Body text: Medium gray for readability
- Interactive elements: Brand colors for recognition

---

## 🎉 Result

The Testify brand creates a **professional, trustworthy, and mission-focused** experience that:
- Welcomes believers worldwide
- Inspires action for evangelism
- Builds community and connection
- Reflects the passion for spreading the Gospel

**"Go ye into all the world, and preach the gospel to every creature." - Mark 16:15**

*Testify - Your global platform for testimony and soul-winning*
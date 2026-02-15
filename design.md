# FindItAI - Design System & UI/UX Specification

## Design Philosophy

### The "Expert Friend" Aesthetic

FindItAI's design embodies the feeling of getting advice from a knowledgeable friend who genuinely wants to help you make the right purchase decision. The interface prioritizes:

- **Clarity over complexity**: No overwhelming filters, just a simple conversation
- **Trust through transparency**: Every recommendation comes with clear reasoning
- **Calm confidence**: Professional design that doesn't feel corporate or pushy
- **Contextual intelligence**: UI adapts to user needs and Indian market context

### Core Design Principles

**1. Conversational, Not Transactional**
The interface should feel like a dialogue, not a database query. Every element reinforces the natural language interaction model.

**2. Mobile-First for Bharat**
- Optimized for one-handed use on 5-6" screens
- Works seamlessly on 3G/4G networks with progressive loading
- Touch targets minimum 44x44px for easy tapping
- Readable in bright outdoor conditions (high contrast)

**3. The Power of Three**
Never overwhelm users with endless options. Three curated recommendations create decision confidence, not paralysis.

**4. Transparent by Design**
Users should always understand why they're seeing specific recommendations. Bias mitigation isn't just backend logic—it's visible in the UI.

**5. Performance as a Feature**
Fast loading isn't just technical—it's part of the user experience. Skeleton loaders and optimistic UI make the app feel instant.

---

## Visual Identity

### Color Palette

**Primary Colors**
```css
--navy-900: #0A1628;      /* Deep Navy - Primary text, headers */
--navy-800: #1A2B47;      /* Dark Navy - Secondary text */
--navy-700: #2A3F5F;      /* Medium Navy - Borders, dividers */
--navy-600: #3A5377;      /* Light Navy - Disabled states */
```

**Accent Colors**
```css
--orange-500: #FF6B35;    /* Action Orange - Primary CTAs */
--orange-400: #FF8555;    /* Light Orange - Hover states */
--orange-600: #E55A2B;    /* Dark Orange - Active states */

--blue-500: #2E86DE;      /* Electric Blue - Links, info */
--blue-400: #54A0FF;      /* Light Blue - Hover states */
--blue-600: #1E5FAA;      /* Dark Blue - Active states */
```

**Neutral Colors**
```css
--white: #FFFFFF;         /* Clean White - Backgrounds */
--gray-50: #F8F9FA;       /* Off White - Subtle backgrounds */
--gray-100: #E9ECEF;      /* Light Gray - Borders */
--gray-200: #DEE2E6;      /* Medium Gray - Dividers */
--gray-300: #CED4DA;      /* Dark Gray - Placeholder text */
```

**Semantic Colors**
```css
--success-500: #10B981;   /* Green - Success states */
--warning-500: #F59E0B;   /* Amber - Warning states */
--error-500: #EF4444;     /* Red - Error states */
--info-500: #3B82F6;      /* Blue - Info states */
```

**Usage Guidelines**
- Primary CTAs: Action Orange (#FF6B35)
- Secondary CTAs: Electric Blue (#2E86DE)
- Text hierarchy: Navy-900 (headings) → Navy-800 (body) → Navy-600 (captions)
- Backgrounds: White for cards, Gray-50 for page background
- Always maintain WCAG AA contrast ratio (4.5:1 for text)

### Typography System

**Font Families**
```css
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-secondary: 'Roboto', 'Helvetica Neue', Arial, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

**Type Scale**
```css
/* Display - Hero headings */
--text-4xl: 2.25rem;      /* 36px - line-height: 2.5rem */
--text-3xl: 1.875rem;     /* 30px - line-height: 2.25rem */
--text-2xl: 1.5rem;       /* 24px - line-height: 2rem */

/* Headings */
--text-xl: 1.25rem;       /* 20px - line-height: 1.75rem */
--text-lg: 1.125rem;      /* 18px - line-height: 1.75rem */

/* Body */
--text-base: 1rem;        /* 16px - line-height: 1.5rem */
--text-sm: 0.875rem;      /* 14px - line-height: 1.25rem */
--text-xs: 0.75rem;       /* 12px - line-height: 1rem */
```

**Font Weights**
```css
--font-regular: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

**Typography Usage**
- Hero Search Placeholder: text-xl, font-regular, navy-600
- Product Name: text-lg, font-semibold, navy-900
- Product Price: text-2xl, font-bold, navy-900
- AI Reasoning: text-base, font-regular, navy-800
- Labels/Badges: text-xs, font-semibold, uppercase
- Body Text: text-base, font-regular, navy-800

### Spacing System (Tailwind-based)

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
```

### Border Radius

```css
--radius-sm: 0.375rem;    /* 6px - Small elements */
--radius-md: 0.5rem;      /* 8px - Cards, buttons */
--radius-lg: 0.75rem;     /* 12px - Modals */
--radius-xl: 1rem;        /* 16px - Large cards */
--radius-2xl: 1.5rem;     /* 24px - Hero elements */
--radius-full: 9999px;    /* Pill shape - Search bar */
```

### Shadows

```css
--shadow-sm: 0 1px 2px 0 rgba(10, 22, 40, 0.05);
--shadow-md: 0 4px 6px -1px rgba(10, 22, 40, 0.1);
--shadow-lg: 0 10px 15px -3px rgba(10, 22, 40, 0.1);
--shadow-xl: 0 20px 25px -5px rgba(10, 22, 40, 0.1);
--shadow-2xl: 0 25px 50px -12px rgba(10, 22, 40, 0.25);
```

---

## Component Library

### 1. Hero Search Component

**Purpose**: The primary interaction point—a conversational search bar that accepts natural language queries.

**Visual Specifications**
```
Desktop (≥1024px):
- Width: 600px (centered)
- Height: 64px
- Border radius: 32px (pill shape)
- Shadow: shadow-lg
- Background: white
- Border: 2px solid gray-100 (default), blue-500 (focus)

Mobile (≤768px):
- Width: calc(100vw - 32px)
- Height: 56px
- Border radius: 28px
```

**Anatomy**
```
┌─────────────────────────────────────────────────────────┐
│  🔍  [What are you looking for?]              🎤  🌐   │
└─────────────────────────────────────────────────────────┘
 Icon   Placeholder Text                      Voice Lang
```

**States**
- Default: Gray-100 border, navy-600 placeholder
- Focus: Blue-500 border, navy-900 text, subtle glow
- Typing: Navy-900 text, auto-suggestions appear below
- Loading: Animated gradient background, "Thinking..." text
- Error: Error-500 border, shake animation

**Interactions**
- Click/Tap: Focus with smooth border color transition (200ms)
- Voice Button: Pulse animation when active
- Language Selector: Dropdown with flag icons
- Auto-suggestions: Fade in from top (stagger 50ms each)

**Code Example**
```jsx
<div className="relative w-full max-w-[600px] mx-auto">
  <motion.div
    initial={{ scale: 0.95, opacity: 0 }}
    animate={{ scale: 1, opacity: 1 }}
    className="flex items-center gap-3 px-6 py-4 bg-white rounded-full shadow-lg border-2 border-gray-100 focus-within:border-blue-500 transition-colors"
  >
    <SearchIcon className="w-5 h-5 text-navy-600" />
    <input
      type="text"
      placeholder="What are you looking for?"
      className="flex-1 text-base text-navy-900 placeholder:text-navy-600 outline-none"
    />
    <button className="p-2 hover:bg-gray-50 rounded-full transition-colors">
      <MicIcon className="w-5 h-5 text-orange-500" />
    </button>
    <LanguageSelector />
  </motion.div>
</div>
```

### 2. Skeleton Loader ("Thinking..." Animation)

**Purpose**: Manage perceived latency during AI processing with engaging animations.

**Visual Design**
```
┌─────────────────────────────────────────┐
│  🤖 Finding the perfect match for you   │
│                                         │
│  ▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                         │
│  ⚡ Analyzing 247 products...           │
└─────────────────────────────────────────┘
```

**Animation Sequence**
1. Robot icon bounces (0-500ms)
2. Progress bar fills with gradient shimmer (500-2000ms)
3. Status text updates every 500ms:
   - "Analyzing products..."
   - "Understanding your needs..."
   - "Ranking best matches..."
   - "Almost there..."

**Framer Motion Implementation**
```jsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  className="flex flex-col items-center gap-4 py-12"
>
  <motion.div
    animate={{ y: [0, -10, 0] }}
    transition={{ repeat: Infinity, duration: 1.5 }}
  >
    <RobotIcon className="w-12 h-12 text-blue-500" />
  </motion.div>
  
  <p className="text-lg font-medium text-navy-800">
    Finding the perfect match for you
  </p>
  
  <div className="w-64 h-2 bg-gray-100 rounded-full overflow-hidden">
    <motion.div
      className="h-full bg-gradient-to-r from-blue-500 to-orange-500"
      initial={{ width: "0%" }}
      animate={{ width: "100%" }}
      transition={{ duration: 2, ease: "easeInOut" }}
    />
  </div>
  
  <motion.p
    key={statusText}
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    className="text-sm text-navy-600"
  >
    ⚡ {statusText}
  </motion.p>
</motion.div>
```

### 3. Product Card Component

**Purpose**: Display one of three curated product recommendations with clear reasoning.

**Visual Specifications**
```
Desktop: 360px width × auto height
Mobile: calc(100vw - 32px) × auto height
Padding: 20px
Border radius: 16px
Shadow: shadow-md (default), shadow-xl (hover)
Background: white
Border: 1px solid gray-100
```

**Anatomy**
```
┌─────────────────────────────────────────┐
│ [1] ABSOLUTE BEST MATCH            ⭐   │
├─────────────────────────────────────────┤
│                                         │
│         [Product Image]                 │
│                                         │
├─────────────────────────────────────────┤
│ Samsung Galaxy M34 5G                   │
│ ₹14,999  ₹18,999  21% OFF              │
│ ⭐ 4.3 (12,453 reviews)                 │
├─────────────────────────────────────────┤
│ 💡 This phone has IP68 rating, 6000mAh │
│ battery, and Gorilla Glass protection—  │
│ perfect for outdoor use                 │
├─────────────────────────────────────────┤
│ ✓ 6000mAh battery                       │
│ ✓ IP67 water resistance                 │
│ ✓ Gorilla Glass 5                       │
├─────────────────────────────────────────┤
│  [Buy on Amazon →]    [Why this? ℹ️]   │
└─────────────────────────────────────────┘
```

**Rank Badge Design**
- Position: Top-left corner
- Size: 32px × 32px circle
- Background: Gradient based on rank
  - Rank 1: Gold gradient (#FFD700 → #FFA500)
  - Rank 2: Silver gradient (#C0C0C0 → #808080)
  - Rank 3: Bronze gradient (#CD7F32 → #8B4513)
- Text: White, bold, centered

**Label Design**
- "ABSOLUTE BEST MATCH" (Rank 1): Orange-500 background
- "VALUE FOR MONEY" (Rank 2): Blue-500 background
- "TOP ALTERNATIVE" (Rank 3): Navy-700 background
- Typography: text-xs, font-semibold, uppercase, white text
- Padding: 4px 12px
- Border radius: 12px (pill)

**Price Display**
```jsx
<div className="flex items-baseline gap-2">
  <span className="text-2xl font-bold text-navy-900">₹14,999</span>
  <span className="text-base text-gray-300 line-through">₹18,999</span>
  <span className="px-2 py-1 text-xs font-semibold text-success-500 bg-success-500/10 rounded">
    21% OFF
  </span>
</div>
```

**AI Reasoning Section**
- Icon: 💡 (lightbulb emoji)
- Background: Blue-50
- Border-left: 3px solid blue-500
- Padding: 12px
- Typography: text-base, font-regular, navy-800
- Max lines: 3 (with ellipsis)

**CTA Buttons**
```jsx
<div className="flex gap-3">
  <motion.button
    whileHover={{ scale: 1.02 }}
    whileTap={{ scale: 0.98 }}
    className="flex-1 px-6 py-3 bg-orange-500 text-white font-semibold rounded-lg shadow-md hover:bg-orange-600 transition-colors"
  >
    Buy on Amazon →
  </motion.button>
  
  <button className="p-3 border border-gray-200 rounded-lg hover:bg-gray-50 transition-colors">
    <InfoIcon className="w-5 h-5 text-navy-600" />
  </button>
</div>
```


### 4. Transparency Tooltip Component

**Purpose**: Explain recommendation reasoning and build trust by showing how products were selected.

**Trigger**: Hover (desktop) or tap (mobile) on "Why this?" info icon

**Visual Design**
```
┌─────────────────────────────────────────┐
│ Why we recommended this                 │
├─────────────────────────────────────────┤
│ ✓ Matches your durability requirement   │
│ ✓ Within your ₹15,000 budget           │
│ ✓ High user ratings (4.3/5)            │
│ ✓ Verified purchase reviews             │
│                                         │
│ Bias Score: Low (0.15/1.0) ✅          │
│                                         │
│ This recommendation is based on         │
│ verified data, not commission rates.    │
└─────────────────────────────────────────┘
```

**Specifications**
- Width: 320px (desktop), 280px (mobile)
- Background: White
- Border: 1px solid gray-200
- Shadow: shadow-xl
- Border radius: 12px
- Padding: 16px
- Arrow pointing to trigger element

**Bias Score Indicator**
```jsx
<div className="flex items-center gap-2 p-3 bg-gray-50 rounded-lg">
  <span className="text-sm font-medium text-navy-800">Bias Score:</span>
  <div className="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
    <div 
      className="h-full bg-success-500"
      style={{ width: '15%' }}
    />
  </div>
  <span className="text-sm font-semibold text-success-500">Low (0.15)</span>
  <CheckCircleIcon className="w-4 h-4 text-success-500" />
</div>
```

**Animation**
```jsx
<motion.div
  initial={{ opacity: 0, scale: 0.95, y: -10 }}
  animate={{ opacity: 1, scale: 1, y: 0 }}
  exit={{ opacity: 0, scale: 0.95, y: -10 }}
  transition={{ duration: 0.2 }}
  className="absolute z-50 w-80 p-4 bg-white border border-gray-200 rounded-xl shadow-xl"
>
  {/* Tooltip content */}
</motion.div>
```

### 5. Voice Search Modal

**Purpose**: Provide visual feedback during voice input and transcription.

**Visual Design**
```
┌─────────────────────────────────────────┐
│              Listening...               │
│                                         │
│         ╱╲    ╱╲    ╱╲    ╱╲           │
│        ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲          │
│       ╱    ╲╱    ╲╱    ╲╱    ╲         │
│                                         │
│  🇮🇳 Hindi (हिंदी)  [Change]           │
│                                         │
│  "किसान के लिए 15 हजार से कम..."      │
│                                         │
│           [Stop Recording]              │
└─────────────────────────────────────────┘
```

**Specifications**
- Size: 400px × 500px (desktop), full-screen (mobile)
- Background: White with subtle gradient
- Border radius: 24px (desktop), 0 (mobile)
- Backdrop: rgba(10, 22, 40, 0.5) blur(8px)
- Center-aligned content

**Waveform Animation**
```jsx
<div className="flex items-end justify-center gap-1 h-32">
  {[...Array(12)].map((_, i) => (
    <motion.div
      key={i}
      className="w-2 bg-gradient-to-t from-orange-500 to-blue-500 rounded-full"
      animate={{
        height: ['20%', '100%', '20%'],
      }}
      transition={{
        duration: 1,
        repeat: Infinity,
        delay: i * 0.1,
        ease: 'easeInOut',
      }}
    />
  ))}
</div>
```

**States**
1. Listening: Animated waveform, "Listening..." text
2. Processing: Spinner, "Processing your voice..." text
3. Transcribed: Show transcription with edit option
4. Error: Error message with retry button

### 6. Search History Sidebar

**Purpose**: Quick access to recent searches for returning users.

**Visual Design**
```
┌─────────────────────────────────────┐
│ Recent Searches                     │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ Best durable smartphone...      │ │
│ │ 2 hours ago • 3 results         │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ Laptop for video editing...     │ │
│ │ Yesterday • 3 results           │ │
│ └─────────────────────────────────┘ │
│                                     │
│ [Clear History]                     │
└─────────────────────────────────────┘
```

**Specifications**
- Width: 320px (desktop), slide-in drawer (mobile)
- Background: Gray-50
- Border-left: 1px solid gray-200
- Padding: 24px
- Fixed position on right side

**History Card**
```jsx
<motion.button
  whileHover={{ x: -4 }}
  className="w-full p-4 text-left bg-white rounded-lg shadow-sm border border-gray-100 hover:border-blue-500 transition-colors"
>
  <p className="text-base font-medium text-navy-900 truncate">
    {query}
  </p>
  <p className="text-xs text-navy-600 mt-1">
    {timeAgo} • {resultCount} results
  </p>
</motion.button>
```

### 7. Affiliate Disclosure Banner

**Purpose**: Transparent communication about the affiliate model.

**Visual Design**
```
┌─────────────────────────────────────────────────────────┐
│ ℹ️  We may earn a commission from purchases. This      │
│    doesn't affect our recommendations.  [Learn More] ✕ │
└─────────────────────────────────────────────────────────┘
```

**Specifications**
- Position: Fixed bottom (mobile), top banner (desktop)
- Background: Blue-50
- Border-top: 2px solid blue-500
- Padding: 12px 16px
- Typography: text-sm, navy-800
- Dismissible with localStorage persistence

**Animation**
```jsx
<motion.div
  initial={{ y: 100, opacity: 0 }}
  animate={{ y: 0, opacity: 1 }}
  exit={{ y: 100, opacity: 0 }}
  transition={{ type: 'spring', damping: 25 }}
  className="fixed bottom-0 left-0 right-0 z-50 p-4 bg-blue-50 border-t-2 border-blue-500"
>
  {/* Banner content */}
</motion.div>
```

### 8. Language Selector Dropdown

**Purpose**: Allow users to switch between English and regional Indian languages.

**Visual Design**
```
┌─────────────────────────┐
│ 🇮🇳 English          ✓  │
│ 🇮🇳 हिंदी (Hindi)       │
│ 🇮🇳 தமிழ் (Tamil)       │
│ 🇮🇳 తెలుగు (Telugu)     │
│ 🇮🇳 বাংলা (Bengali)     │
│ 🇮🇳 मराठी (Marathi)     │
│ 🇮🇳 ગુજરાતી (Gujarati)  │
│ 🇮🇳 ಕನ್ನಡ (Kannada)     │
│ 🇮🇳 മലയാളം (Malayalam)  │
└─────────────────────────┘
```

**Specifications**
- Width: 240px
- Background: White
- Shadow: shadow-lg
- Border radius: 12px
- Max height: 320px (scrollable)
- Each item: 44px height (touch-friendly)

---

## Responsive Grid System

### Breakpoints (Tailwind)

```css
/* Mobile First Approach */
sm: 640px   /* Small tablets */
md: 768px   /* Tablets */
lg: 1024px  /* Laptops */
xl: 1280px  /* Desktops */
2xl: 1536px /* Large desktops */
```

### Layout Grid

**Mobile (< 768px)**
```
┌─────────────────────┐
│   [Search Bar]      │
│                     │
│   [Product Card 1]  │
│   [Product Card 2]  │
│   [Product Card 3]  │
│                     │
│   [History Button]  │
└─────────────────────┘

- Single column
- Full-width cards
- Vertical stacking
- 16px side margins
```

**Tablet (768px - 1024px)**
```
┌─────────────────────────────┐
│      [Search Bar]           │
│                             │
│  [Card 1]      [Card 2]     │
│                             │
│  [Card 3]                   │
│                             │
│  [History Sidebar]          │
└─────────────────────────────┘

- 2-column grid for cards
- Search bar centered
- 24px margins
```

**Desktop (≥ 1024px)**
```
┌─────────────────────────────────────────┐
│           [Search Bar]                  │
│                                         │
│  [Card 1]  [Card 2]  [Card 3]  [History]│
│                                         │
└─────────────────────────────────────────┘

- 3-column grid for cards
- History sidebar on right
- Max width: 1280px (centered)
- 32px margins
```

### Container Specifications

```jsx
<div className="container mx-auto px-4 sm:px-6 lg:px-8 max-w-7xl">
  {/* Content */}
</div>
```

**Product Grid**
```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6 lg:gap-8">
  {products.map(product => (
    <ProductCard key={product.id} {...product} />
  ))}
</div>
```

---

## Animation Guidelines (Framer Motion)

### Animation Principles

1. **Purposeful**: Every animation should serve a functional purpose
2. **Subtle**: Animations should enhance, not distract
3. **Fast**: Keep durations under 300ms for UI feedback
4. **Natural**: Use easing functions that mimic real-world physics
5. **Accessible**: Respect `prefers-reduced-motion` user preference

### Standard Durations

```javascript
const ANIMATION_DURATIONS = {
  instant: 0.1,      // 100ms - Micro-interactions
  fast: 0.2,         // 200ms - Button hovers, focus states
  normal: 0.3,       // 300ms - Card transitions, modals
  slow: 0.5,         // 500ms - Page transitions
  verySlow: 0.8,     // 800ms - Complex animations
};
```

### Easing Functions

```javascript
const EASING = {
  easeOut: [0.0, 0.0, 0.2, 1],        // Fast start, slow end
  easeIn: [0.4, 0.0, 1, 1],           // Slow start, fast end
  easeInOut: [0.4, 0.0, 0.2, 1],      // Smooth both ends
  spring: { type: 'spring', damping: 25, stiffness: 300 },
};
```

### Staggered Entry Animation

**Product Cards Entrance**
```jsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.15,  // 150ms delay between cards
    },
  },
};

const cardVariants = {
  hidden: { opacity: 0, y: 30, scale: 0.95 },
  visible: {
    opacity: 1,
    y: 0,
    scale: 1,
    transition: {
      duration: 0.4,
      ease: [0.0, 0.0, 0.2, 1],
    },
  },
};

<motion.div
  variants={containerVariants}
  initial="hidden"
  animate="visible"
  className="grid grid-cols-1 md:grid-cols-3 gap-6"
>
  {products.map((product, index) => (
    <motion.div key={product.id} variants={cardVariants}>
      <ProductCard {...product} />
    </motion.div>
  ))}
</motion.div>
```


### Micro-interactions

**Button Press Animation**
```jsx
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  transition={{ duration: 0.1 }}
  className="px-6 py-3 bg-orange-500 text-white rounded-lg"
>
  Buy Now
</motion.button>
```

**Card Hover Effect**
```jsx
<motion.div
  whileHover={{ 
    y: -8,
    boxShadow: '0 25px 50px -12px rgba(10, 22, 40, 0.25)',
  }}
  transition={{ duration: 0.2 }}
  className="bg-white rounded-xl shadow-md"
>
  {/* Card content */}
</motion.div>
```

**Loading Spinner**
```jsx
<motion.div
  animate={{ rotate: 360 }}
  transition={{ duration: 1, repeat: Infinity, ease: 'linear' }}
  className="w-8 h-8 border-4 border-gray-200 border-t-orange-500 rounded-full"
/>
```

**Success Checkmark**
```jsx
<motion.svg
  initial={{ pathLength: 0, opacity: 0 }}
  animate={{ pathLength: 1, opacity: 1 }}
  transition={{ duration: 0.5, ease: 'easeInOut' }}
  className="w-16 h-16 text-success-500"
>
  <motion.path
    d="M5 13l4 4L19 7"
    fill="none"
    stroke="currentColor"
    strokeWidth="2"
  />
</motion.svg>
```

**Pulse Animation (Voice Button)**
```jsx
<motion.div
  animate={{
    scale: [1, 1.2, 1],
    opacity: [1, 0.5, 1],
  }}
  transition={{
    duration: 1.5,
    repeat: Infinity,
    ease: 'easeInOut',
  }}
  className="absolute inset-0 bg-orange-500 rounded-full"
/>
```

### Page Transitions

**Search Results Fade In**
```jsx
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  exit={{ opacity: 0 }}
  transition={{ duration: 0.3 }}
>
  {/* Results content */}
</motion.div>
```

**Modal Slide Up**
```jsx
<motion.div
  initial={{ y: '100%', opacity: 0 }}
  animate={{ y: 0, opacity: 1 }}
  exit={{ y: '100%', opacity: 0 }}
  transition={{ type: 'spring', damping: 30, stiffness: 300 }}
  className="fixed inset-x-0 bottom-0 bg-white rounded-t-3xl"
>
  {/* Modal content */}
</motion.div>
```

### Accessibility Considerations

**Respect User Preferences**
```jsx
import { useReducedMotion } from 'framer-motion';

function AnimatedComponent() {
  const shouldReduceMotion = useReducedMotion();
  
  return (
    <motion.div
      animate={shouldReduceMotion ? {} : { y: [0, -10, 0] }}
      transition={shouldReduceMotion ? {} : { duration: 1.5, repeat: Infinity }}
    >
      {/* Content */}
    </motion.div>
  );
}
```

---

## Interaction Patterns

### Touch Gestures (Mobile)

**Swipe to Dismiss**
- History cards: Swipe left to remove
- Modals: Swipe down to close
- Minimum swipe distance: 50px
- Velocity threshold: 500px/s

**Pull to Refresh**
- Search results page
- Visual indicator: Animated spinner
- Haptic feedback on trigger

**Long Press**
- Product cards: Show quick actions menu
- Search history: Delete option
- Minimum press duration: 500ms

### Haptic Feedback (Mobile)

```javascript
// Light tap for button presses
navigator.vibrate(10);

// Medium tap for selections
navigator.vibrate(20);

// Success feedback
navigator.vibrate([10, 50, 10]);

// Error feedback
navigator.vibrate([50, 100, 50]);
```

**When to Use Haptics**
- CTA button taps (Buy Now)
- Voice recording start/stop
- Search submission
- Product card selection
- Error states

### Keyboard Navigation

**Tab Order**
1. Search input
2. Voice button
3. Language selector
4. Product card 1 (focus on "Buy Now")
5. Product card 1 info button
6. Product card 2...
7. History sidebar items

**Keyboard Shortcuts**
- `/` - Focus search bar
- `Esc` - Close modals/dropdowns
- `Enter` - Submit search
- `Arrow keys` - Navigate suggestions
- `Tab` - Move between elements
- `Space` - Activate buttons

**Focus Indicators**
```css
.focus-visible:focus {
  outline: 2px solid var(--blue-500);
  outline-offset: 2px;
  border-radius: 4px;
}
```

---

## Accessibility Standards

### WCAG 2.1 AA Compliance

**Color Contrast**
- Text on white: Minimum 4.5:1 ratio
- Large text (≥18px): Minimum 3:1 ratio
- UI components: Minimum 3:1 ratio
- Test all color combinations with contrast checker

**Text Sizing**
- Base font size: 16px (1rem)
- Allow browser zoom up to 200%
- No horizontal scrolling at 200% zoom
- Line height: 1.5 for body text

**Focus Management**
- Visible focus indicators on all interactive elements
- Logical tab order
- Skip to main content link
- Focus trap in modals

**Screen Reader Support**
```jsx
// Semantic HTML
<main aria-label="Product search results">
  <section aria-labelledby="results-heading">
    <h2 id="results-heading" className="sr-only">
      Search Results
    </h2>
    {/* Product cards */}
  </section>
</main>

// ARIA labels
<button aria-label="Start voice search">
  <MicIcon />
</button>

// Live regions for dynamic content
<div aria-live="polite" aria-atomic="true">
  {isLoading ? 'Searching for products...' : `Found ${count} products`}
</div>

// Hidden text for context
<span className="sr-only">
  Product rank 1 of 3
</span>
```

**Screen Reader Only Class**
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

### Alternative Text

**Product Images**
```jsx
<img
  src={product.imageUrl}
  alt={`${product.brand} ${product.name} - ${product.price} INR`}
  loading="lazy"
/>
```

**Decorative Icons**
```jsx
<SearchIcon aria-hidden="true" />
```

---

## Performance Optimization

### Image Optimization

**Responsive Images**
```jsx
<img
  src={product.imageUrl}
  srcSet={`
    ${product.imageUrl}?w=400 400w,
    ${product.imageUrl}?w=800 800w,
    ${product.imageUrl}?w=1200 1200w
  `}
  sizes="(max-width: 768px) 100vw, (max-width: 1024px) 50vw, 33vw"
  alt={product.name}
  loading="lazy"
/>
```

**Next.js Image Component**
```jsx
import Image from 'next/image';

<Image
  src={product.imageUrl}
  alt={product.name}
  width={400}
  height={400}
  quality={85}
  placeholder="blur"
  blurDataURL={product.blurHash}
/>
```

### Progressive Loading

**Skeleton Screens**
- Show layout structure immediately
- Replace with real content as it loads
- Maintain consistent dimensions to prevent layout shift

**Lazy Loading**
- Images: `loading="lazy"` attribute
- Components: React.lazy() for code splitting
- Below-the-fold content: Intersection Observer

**Optimistic UI**
- Show search results immediately (from cache)
- Update with fresh data in background
- Smooth transitions between states

### Bundle Optimization

**Code Splitting**
```javascript
// Route-based splitting
const VoiceSearch = lazy(() => import('./components/VoiceSearch'));
const SearchHistory = lazy(() => import('./components/SearchHistory'));

// Component-based splitting
const ProductCard = lazy(() => import('./components/ProductCard'));
```

**Tree Shaking**
- Import only needed components
- Use ES6 modules
- Avoid default exports for libraries

```javascript
// Good
import { motion } from 'framer-motion';

// Avoid
import * as FramerMotion from 'framer-motion';
```

---

## Dark Mode Support (Future)

### Color Palette (Dark)

```css
/* Dark Mode Colors */
--dark-bg-primary: #0A1628;
--dark-bg-secondary: #1A2B47;
--dark-bg-tertiary: #2A3F5F;

--dark-text-primary: #F8F9FA;
--dark-text-secondary: #DEE2E6;
--dark-text-tertiary: #ADB5BD;

--dark-border: #3A5377;
--dark-shadow: rgba(0, 0, 0, 0.5);
```

### Implementation

```jsx
// Tailwind dark mode
<div className="bg-white dark:bg-dark-bg-primary text-navy-900 dark:text-dark-text-primary">
  {/* Content */}
</div>

// CSS variables approach
:root {
  --bg-primary: #FFFFFF;
  --text-primary: #0A1628;
}

[data-theme='dark'] {
  --bg-primary: #0A1628;
  --text-primary: #F8F9FA;
}
```

---

## Component States

### Button States

**Primary CTA (Buy Now)**
```
Default:    bg-orange-500, text-white
Hover:      bg-orange-600, scale(1.02)
Active:     bg-orange-700, scale(0.98)
Disabled:   bg-gray-300, text-gray-500, cursor-not-allowed
Loading:    bg-orange-500, spinner icon, pointer-events-none
```

**Secondary Button (Info)**
```
Default:    border-gray-200, text-navy-600
Hover:      border-blue-500, text-blue-500, bg-blue-50
Active:     border-blue-600, text-blue-600
Disabled:   border-gray-100, text-gray-400
```

### Input States

**Search Bar**
```
Default:    border-gray-100, placeholder-navy-600
Focus:      border-blue-500, ring-4 ring-blue-500/20
Error:      border-error-500, ring-4 ring-error-500/20
Success:    border-success-500, ring-4 ring-success-500/20
Disabled:   bg-gray-50, cursor-not-allowed
```

### Card States

**Product Card**
```
Default:    shadow-md, border-gray-100
Hover:      shadow-xl, translateY(-8px)
Active:     shadow-lg, translateY(-4px)
Selected:   border-blue-500, ring-2 ring-blue-500
Loading:    Skeleton with shimmer animation
Error:      border-error-500, error message overlay
```

---

## Error States & Empty States

### Error Message Design

**Inline Error (Form)**
```jsx
<div className="flex items-start gap-2 p-3 bg-error-50 border-l-4 border-error-500 rounded">
  <AlertIcon className="w-5 h-5 text-error-500 flex-shrink-0 mt-0.5" />
  <div>
    <p className="text-sm font-medium text-error-700">
      Unable to process your search
    </p>
    <p className="text-xs text-error-600 mt-1">
      Please check your internet connection and try again.
    </p>
  </div>
</div>
```

**Full Page Error**
```jsx
<div className="flex flex-col items-center justify-center min-h-[400px] px-4">
  <motion.div
    initial={{ scale: 0 }}
    animate={{ scale: 1 }}
    transition={{ type: 'spring', damping: 15 }}
  >
    <ErrorIcon className="w-20 h-20 text-error-500 mb-4" />
  </motion.div>
  <h2 className="text-2xl font-bold text-navy-900 mb-2">
    Oops! Something went wrong
  </h2>
  <p className="text-base text-navy-600 text-center max-w-md mb-6">
    We couldn't find any products matching your search. Try rephrasing your query or check your connection.
  </p>
  <button className="px-6 py-3 bg-orange-500 text-white rounded-lg">
    Try Again
  </button>
</div>
```

### Empty State Design

**No Search Results**
```jsx
<div className="flex flex-col items-center justify-center py-16 px-4">
  <EmptyBoxIcon className="w-24 h-24 text-gray-300 mb-4" />
  <h3 className="text-xl font-semibold text-navy-900 mb-2">
    No products found
  </h3>
  <p className="text-base text-navy-600 text-center max-w-md mb-6">
    We couldn't find any products matching "{query}". Try using different keywords or check the spelling.
  </p>
  <div className="flex gap-3">
    <button className="px-4 py-2 border border-gray-200 rounded-lg">
      Clear Search
    </button>
    <button className="px-4 py-2 bg-blue-500 text-white rounded-lg">
      Browse Popular Products
    </button>
  </div>
</div>
```

**Empty Search History**
```jsx
<div className="flex flex-col items-center justify-center py-12 px-4">
  <ClockIcon className="w-16 h-16 text-gray-300 mb-3" />
  <p className="text-sm text-navy-600 text-center">
    Your search history will appear here
  </p>
</div>
```

---

## Loading States

### Skeleton Loader Patterns

**Product Card Skeleton**
```jsx
<div className="bg-white rounded-xl p-5 shadow-md border border-gray-100">
  <div className="animate-pulse">
    {/* Rank badge */}
    <div className="w-8 h-8 bg-gray-200 rounded-full mb-3" />
    
    {/* Image */}
    <div className="w-full aspect-square bg-gray-200 rounded-lg mb-4" />
    
    {/* Title */}
    <div className="h-5 bg-gray-200 rounded w-3/4 mb-2" />
    
    {/* Price */}
    <div className="h-6 bg-gray-200 rounded w-1/2 mb-4" />
    
    {/* Reasoning */}
    <div className="space-y-2 mb-4">
      <div className="h-4 bg-gray-200 rounded w-full" />
      <div className="h-4 bg-gray-200 rounded w-5/6" />
    </div>
    
    {/* Features */}
    <div className="space-y-2 mb-4">
      <div className="h-3 bg-gray-200 rounded w-2/3" />
      <div className="h-3 bg-gray-200 rounded w-3/4" />
      <div className="h-3 bg-gray-200 rounded w-1/2" />
    </div>
    
    {/* Button */}
    <div className="h-12 bg-gray-200 rounded-lg" />
  </div>
</div>
```

**Shimmer Effect**
```css
@keyframes shimmer {
  0% {
    background-position: -1000px 0;
  }
  100% {
    background-position: 1000px 0;
  }
}

.shimmer {
  animation: shimmer 2s infinite linear;
  background: linear-gradient(
    to right,
    #f0f0f0 0%,
    #f8f8f8 50%,
    #f0f0f0 100%
  );
  background-size: 1000px 100%;
}
```

---

## Design Tokens (Tailwind Config)

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        navy: {
          900: '#0A1628',
          800: '#1A2B47',
          700: '#2A3F5F',
          600: '#3A5377',
        },
        orange: {
          600: '#E55A2B',
          500: '#FF6B35',
          400: '#FF8555',
        },
        blue: {
          600: '#1E5FAA',
          500: '#2E86DE',
          400: '#54A0FF',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      boxShadow: {
        'sm': '0 1px 2px 0 rgba(10, 22, 40, 0.05)',
        'md': '0 4px 6px -1px rgba(10, 22, 40, 0.1)',
        'lg': '0 10px 15px -3px rgba(10, 22, 40, 0.1)',
        'xl': '0 20px 25px -5px rgba(10, 22, 40, 0.1)',
        '2xl': '0 25px 50px -12px rgba(10, 22, 40, 0.25)',
      },
      animation: {
        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
        'bounce-slow': 'bounce 2s infinite',
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
};
```

---

## Design Checklist

### Before Development
- [ ] All color combinations tested for WCAG AA contrast
- [ ] Typography scale defined and documented
- [ ] Component states designed (hover, active, disabled, error)
- [ ] Responsive breakpoints planned for all components
- [ ] Animation durations and easing functions specified
- [ ] Icon set selected and licensed
- [ ] Image optimization strategy defined

### During Development
- [ ] Design tokens implemented in Tailwind config
- [ ] Component library built with Storybook (optional)
- [ ] Accessibility tested with screen readers
- [ ] Keyboard navigation verified
- [ ] Touch targets meet 44x44px minimum
- [ ] Loading states implemented for all async operations
- [ ] Error states designed and implemented

### Before Launch
- [ ] Cross-browser testing (Chrome, Safari, Firefox, Edge)
- [ ] Mobile device testing (iOS, Android)
- [ ] Performance audit (Lighthouse score > 90)
- [ ] Accessibility audit (WCAG 2.1 AA compliance)
- [ ] User testing with target audience
- [ ] Dark mode support (if applicable)
- [ ] RTL support for regional languages (if applicable)

---

**Document Version**: 1.0  
**Last Updated**: February 15, 2026  
**Design Lead**: [Your Name]  
**Status**: Ready for Development

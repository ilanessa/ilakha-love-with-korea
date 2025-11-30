# Design Guidelines: Love with Korean - Language Learning Platform

## Design Approach
**Reference-Based Approach**: Drawing inspiration from Duolingo's gamified learning experience combined with Notion's clean card-based layouts and Linear's modern typography system.

## Core Design Principles
- **Gamification Focus**: Emphasize progress, achievements, and daily streaks to motivate consistent learning
- **Playful Professionalism**: Balance friendly mascot-driven personality with clean, functional interface
- **Information Hierarchy**: Clear distinction between navigation, content sections, and interactive elements

## Typography System
**Font Family**: Inter (via Google Fonts)

**Hierarchy**:
- Page Headers: 28px, weight 700
- Section Headers: 20px, weight 600  
- Card Titles: 18px, weight 600
- Body Text: 16px, weight 400/500
- Labels/Meta: 14px, weight 500
- Small Text: 12px, weight 400

## Layout System
**Spacing Units**: Use Tailwind-equivalent spacing - primarily 4, 8, 12, 16, 20, 24, 32px

**Grid System**:
- Stats Grid: 4-column auto-fit (min 240px)
- Lesson Categories: 3-column auto-fit (min 280px)
- Calendar: 7-column fixed grid

**Border Radius Scale**:
- Small: 8px (buttons, small cards)
- Medium: 12px (icons, inputs)
- Large: 16px (navigation items)
- XL: 20px (standard cards)
- 2XL: 24px (major content containers)

## Component Library

### Navigation
- **Fixed Sidebar** (280px width, full height)
- Mascot logo at top with app title
- Icon + text navigation items with active states
- User profile section at bottom
- **Mobile**: Bottom navigation bar (fixed, 4-5 items)

### Cards & Containers
- **Stat Cards**: Icon + number + label, hover lift effect
- **Category Cards**: Large icon, title, description, progress bar, lock state for unavailable content
- **Activity Cards**: Icon, description text, action button horizontal layout
- **Calendar Container**: Header with month navigation, 7-column grid, legend below

### Interactive Elements
- **Primary Buttons**: Rounded, medium padding (10px 20px), slight hover lift
- **Navigation Arrows**: 40px square, icon-centered, rounded
- **FAQ Accordions**: Clickable question headers with chevron indicators
- **Calendar Days**: Square aspect ratio, clickable, visual states for today/completed/hover

### Progress Indicators
- **Progress Bars**: Horizontal fills with percentage labels
- **Activity Dots**: Small circular indicators on calendar days
- **Stat Numbers**: Large, bold display with contextual icons

### Mascot Integration
- Large hamster emoji (🐹) in welcome section with subtle bounce animation
- Smaller hamster in logo area with glow effect
- Use as encouraging visual element, not throughout every section

## Animations & Interactions
**Minimal Approach**:
- Subtle bounce on mascot (2s infinite ease-in-out)
- Fade-in sections on navigation (0.5s ease)
- Card hover lifts (-4px translateY, shadow increase)
- Button hover lifts (-2px translateY)
- Smooth transitions on all interactive states (0.3s ease)

## Specific Sections

### Home Dashboard
- Welcome header with large mascot and greeting text
- 4-stat grid showcasing key metrics
- Recent activity feed with action prompts

### Calendar View
- Month navigation with current month centered
- Week day headers above grid
- Visual legend explaining day states
- Day details panel below calendar showing selected day information

### Lessons Section
- Category cards grid at top (Hangul, Verbs, Grammar)
- Active category expands to show lesson type options
- Lesson cards with clear start buttons and lock states

### Help/FAQ
- Collapsible accordion items
- Question as header with chevron indicator
- Answer slides open below when activated

### Support
- Contact option cards (Email, Chat, Community)
- Icon + title + description + action button format

## Images
**No images required** - This application uses emoji icons (🐹, 📚, 🔥, ⭐, ⏱️, etc.) instead of traditional imagery for visual interest and personality. The design is icon and typography-driven rather than photo-based.

## Accessibility
- Consistent icon sizing (20px for navigation, 32px for stats)
- Clear active states for navigation items
- Sufficient contrast for all text elements
- Keyboard navigable interactive elements
- Focus states matching hover states
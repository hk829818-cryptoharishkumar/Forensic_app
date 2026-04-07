# Forensic Case Manager - Modern UI Design System

## Color Palette

### Primary Colors
- **Primary Purple**: `#6C5CE7` - Main brand color, used for primary actions and UI elements
- **Dark Blue**: `#2C3E50` - Secondary professional color for headers and important elements
- **Accent Cyan**: `#00D4FF` - Bright accent for highlights and secondary actions

### Status Colors
- **Success Green**: `#27AE60` - Verified, tamper-safe, closed cases
- **Warning Orange**: `#E67E22` - Attention-required states
- **Error Red**: `#E74C3C` - Critical issues, tampered evidence
- **Info Blue**: `#3498DB` - Information and tips

### Case Status Badges
- **Open**: `#3498DB` (Info Blue)
- **In Progress**: `#F39C12` (Warning Orange)
- **Closed**: `#27AE60` (Success Green)

### Neutral Colors
- **White**: `#FFFFFF` - Main background for cards
- **Light Gray**: `#F8F9FA` - App background
- **Surface Light**: `#F0F2F5` - Secondary backgrounds
- **Text Dark**: `#1A1A1A` - Primary text
- **Text Medium**: `#4A4A4A` - Secondary text
- **Text Light**: `#8E8E93` - Tertiary text

## Typography Hierarchy

### Display Styles
- **Display Large**: 32px, Bold, -0.5 letter spacing
- **Display Medium**: 28px, Bold, -0.3 letter spacing
- **Display Small**: 24px, Bold

### Heading Styles
- **Headline Title**: 20px, W700, -0.2 letter spacing
- **Headline Subtitle**: 18px, W600
- **Headline Small**: 16px, W600

### Body Text
- **Body Large**: 16px, W500, 1.5 line height
- **Body Medium**: 14px, W500, 1.5 line height
- **Body Small**: 12px, W400, 1.4 line height

### Labels & Captions
- **Label Large**: 14px, W600, 0.5 letter spacing
- **Label Medium**: 12px, W600, 0.3 letter spacing
- **Caption**: 12px, W400
- **Hash/Code**: 10px, monospace

## Component Specifications

### Cards
- Border radius: 16px
- Elevation: 0 (flat design)
- Border: 1px `#E0E0E0`
- Padding: 16px
- Background: `#FFFFFF`

### Buttons
- Border radius: 12px
- Padding: 12px vertical, 24px horizontal
- Elevation: 0 (flat)
- Text style: Label Large (W600, 14px)

### Input Fields
- Border radius: 12px
- Background: `#F0F2F5`
- Border: 1px `#E0E0E0`
- Focus border: 2px `#6C5CE7`
- Padding: 12px vertical, 16px horizontal

### Status Badge
- Border radius: 8px
- Padding: 6px vertical, 12px horizontal
- Font: Label Medium
- Background: Status color with 10% opacity
- Border: 1px status color with 30% opacity

## Screen Components

### App Bar
- Height: 56px + additional space for subtitle
- Background: Purple gradient
- Title: Headline Title, White
- Subtitle: 12px, W500, Light purple (`#E8D4FF`)

### Floating Action Button
- Size: 56px or extended
- Background: Primary Purple
- Foreground: White
- Elevation: 4
- Shape: Rounded rectangle (16px)

### Case Card
- Header section with icon + title + status badge
- Description (2-line max, ellipsis)
- Meta info row (date + investigator)
- Horizontal scroll action buttons row
- Spacing between sections: 12px

### Evidence Item
- Thumbnail: 80px × 80px with rounded corners
- Type badge: Top-right corner
- SHA-256 hash display
- Integrity indicator: Icon + status text
- Verified checkmark or tamper warning

### Timeline Event
- Vertical line connector
- Circular icon marker (24px)
- Event title
- Timestamp
- Event description (optional)

## Micro-interactions

### Ripple Effects
- Color: Primary Purple at 20% opacity
- Duration: 300ms

### Button States
- Default: Primary Purple background
- Hover: 10% darker
- Pressed: 20% darker + ripple
- Disabled: Gray at 50% opacity

### Card Tap
- Ripple effect
- Slight scale down (98%)
- Shadow increase on hover

## Empty States
- Icon: 80px circular background with 10% opacity
- Icon color: Primary Purple
- Title: Headline Title
- Subtitle: Body Medium
- Action button: Elevated button

## Accessibility
- Minimum touch target: 48px × 48px
- Color contrast ratio: WCAG AA (4.5:1 for text)
- Focus indicators: 2px border in Primary Purple
- Icon labels: Always paired with text on buttons

## Spacing System (8px base)
- 4px (0.5x)
- 8px (1x)
- 12px (1.5x)
- 16px (2x)
- 24px (3x)
- 32px (4x)
- 48px (6x)

## Animations
- Fade in/out: 200ms
- Slide: 300ms
- Scale: 200ms
- Easing: Material defaults (ease-out for entrance, ease-in for exit)

## Design Tokens Summary
```dart
// Colors
primaryPurple: #6C5CE7
primaryDarkBlue: #2C3E50
accentCyan: #00D4FF
successGreen: #27AE60
warningOrange: #E67E22
errorRed: #E74C3C
infoBlue: #3498DB
white: #FFFFFF
background: #F8F9FA
textDark: #1A1A1A
textMedium: #4A4A4A
textLight: #8E8E93
divider: #E0E0E0

// Border Radius
tiny: 8px
small: 12px
medium: 16px
large: 24px

// Shadows
low: 0px 1px 3px rgba(0,0,0,0.12)
medium: 0px 4px 8px rgba(0,0,0,0.15)
high: 0px 8px 16px rgba(0,0,0,0.2)
```

## Screen Flows

### Home Screen (Case List)
1. Top app bar with case count
2. Search bar
3. Case cards with status badges
4. Horizontal scroll action buttons per card
5. FAB for new case

### Case Detail Screen
1. Header with case info
2. Tab navigation (Evidence, Notes, Timeline, Reports)
3. Content area with specific tab content
4. Bottom floating action buttons for common actions

### Evidence Screen
1. Large action buttons: Capture Photo, Record Audio, Attach Video
2. Evidence list with thumbnails
3. Hash verification display
4. Integrity indicator (Verified/Tampered)

### Notes Screen
1. Text input area
2. Record button + Speech button + Save button
3. Real-time transcription display
4. Notes history list

### Timeline Screen
1. Vertical chronological timeline
2. Event icons and descriptions
3. Timestamps for each event
4. Expandable details

### Report Screen
1. PDF preview
2. Generate Report button
3. QR code display
4. Hash value for verification
5. Download/Share buttons

## PhonePe Inspiration Elements
- Clean, minimal card-based layout
- Trust-focused security indicators
- Horizontal scroll pattern for actions
- Badge system for status
- Gradient header
- Professional typography hierarchy
- Subtle shadows for depth
- Rounded corners on all interactive elements

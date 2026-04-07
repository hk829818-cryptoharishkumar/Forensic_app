# Forensic UI Redesign - Visual Reference Guide

## Color Palette

### Dark Theme Colors

```
BACKGROUND COLORS:
┌─────────────────────────────────────────┐
│ Primary Background    #0A0E27 (Deepest) │ Main UI background
│ Dark Surface          #1A1F3A (Dark)    │ AppBar, surfaces
│ Card Background       #252B45 (Medium)  │ Cards, panels
│ Border/Divider        #3A3F54 (Light)   │ Separators, borders
└─────────────────────────────────────────┘

ACCENT COLORS:
┌─────────────────────────────────────────┐
│ Cyan Primary          #00D4FF            │ Primary action (forensic professional)
│ Purple Secondary      #6C5CE7            │ Secondary actions
└─────────────────────────────────────────┘

STATUS COLORS:
┌─────────────────────────────────────────┐
│ Verified/Secure       #00E676 (Green)    │ ✓ Success, verified hashes
│ Tampered/Error        #FF5252 (Red)      │ ✗ Critical, tampered
│ Pending/Warning       #FFB74D (Amber)    │ ⚠ Pending verification
│ Info                  #29B6F6 (Blue)     │ ℹ Information
└─────────────────────────────────────────┘

TEXT COLORS:
┌─────────────────────────────────────────┐
│ Primary Text          #E0E0E0            │ Main content (light gray)
│ Secondary Text        #B0B0B0            │ Supporting text (medium)
│ Tertiary Text         #808080            │ Hints, labels (dark)
└─────────────────────────────────────────┘

HASH COLORS:
┌─────────────────────────────────────────┐
│ Hash Background       #1A1F3A            │ Monospace container
│ Hash Text             #00D4FF (Cyan)     │ Monospace text
│ Match Highlight       #00E676 (Green)    │ Matching hashes
│ Mismatch Highlight    #FF5252 (Red)      │ Differing hashes
└─────────────────────────────────────────┘
```

---

## UI Components

### 1. Status Badge

Professional status indicator with color-coded styling

```
┌─────────────────────────────────────┐
│ ✓ VERIFIED                          │ (Green border, green icon)
├─────────────────────────────────────┤
│ ✗ TAMPERED                          │ (Red border, red icon)
├─────────────────────────────────────┤
│ ⚠ PENDING                           │ (Amber border, amber icon)
├─────────────────────────────────────┤
│ ℹ INFO                              │ (Blue border, blue icon)
└─────────────────────────────────────┘

Compact Mode:  ✓ VER  (smaller, inline)
```

### 2. Hash Display

Monospace hash with copy functionality

```
┌─────────────────────────────────────────────────┐
│ SHA-256 Hash                                    │
├─────────────────────────────────────────────────┤
│ a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1... │ [📋]
│ (Monospace, cyan text)                          │
└─────────────────────────────────────────────────┘
  ↑ Click icon to copy to clipboard
  ↑ Displays "Hash copied!" toast
```

### 3. Forensic Card

Professional bordered container

```
┌─────────────────────────────────────────┐
│ 🛡 TITLE                                │ (Title with icon)
├─────────────────────────────────────────┤
│ Content area                            │
│ Multiple lines of information           │
│ Professional spacing and styling        │
└─────────────────────────────────────────┘
 Border: 1px solid #3A3F54
 Shadow: 2px blur, 30% black
```

### 4. Status Badges

Security and integrity indicators

```
Security Badges (Inline):
┌──────────┐  ┌────────────┐  ┌─────────────┐
│ 🔒 LOCK  │  │ 📋 IMMUTABLE│  │ 📜 AUDIT LOG│
└──────────┘  └────────────┘  └─────────────┘

Highlighting:
┌──────────────────────┐  ┌──────────────┐
│ 🔒 IMMUTABLE RECORD  │  (Bold border when highlighted)
└──────────────────────┘
```

### 5. Info Panel

Key-value information display

```
┌──────────────────────────────────┐
│ ℹ METADATA                       │
├──────────────────────────────────┤
│ Type:        Disk Image          │
│ ─────────────────────────────────│
│ Size:        256 GB              │
│ ─────────────────────────────────│
│ Status:      Verified            │
└──────────────────────────────────┘
```

### 6. Section Header

Professional section separator

```
═══════════════════════════════════════════════════════════
🛡 HASH VERIFICATION
   Validate integrity and authenticity
═══════════════════════════════════════════════════════════
(Cyan accent line underneath)
```

---

## Navigation Layout

### Sidebar Navigation

```
┌─────────────────────────────────────┐ ┌──────────────────────────┐
│                                     │ │                          │
│  🛡 FORENSIC                        │ │  🛡 CASES                │
│     Investigator                    │ │     Professional Mode    │
│                                     │ │                          │
│ ┌─────────────────────────────────┐ │ │  Case List               │
│ │ 📁 Cases              Active   12│ │ │                          │
│ │    Investigations                 │ │ │  [ ] Case #2024-001     │
│ └─────────────────────────────────┘ │ │  [ ] Case #2024-002     │
│                                     │ │  [ ] Case #2024-003     │
│ ┌─────────────────────────────────┐ │ │                          │
│ │ 📦 Evidence           48        │ │ │  ... more content       │
│ │    Collected evidence             │ │                          │
│ └─────────────────────────────────┘ │ │                          │
│                                     │ │                          │
│ ┌─────────────────────────────────┐ │ │                          │
│ │ 📊 Reports                      │ │ │                          │
│ │    Generated reports             │ │                          │
│ └─────────────────────────────────┘ │ │                          │
│                                     │ │                          │
│ ─────────────────────────────────── │ │                          │
│ v1.0                                │ │                          │
│ ⚙️  🚪                             │ │                          │
│                                     │ │                          │
└─────────────────────────────────────┘ └──────────────────────────┘
  Sidebar (280px)                        Main Content Area
  - Left navigation                      - Tab content
  - Active tab highlight                 - Full-width scrollable
  - Badge counts
```

---

## Evidence Details Screen

### Layout Structure

```
┌──────────────────────────────────────────────────────────────┐
│ ◀ suspect_laptop.img              ✓ VERIFIED              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ 🛡 EVIDENCE DETAILS                                    │  │
│ │ File information and metadata                          │  │
│ ├────────────────────────────────────────────────────────┤  │
│ │                                                        │  │
│ │ [📁] suspect_laptop.img                               │  │
│ │      Case: 2024-001                                   │  │
│ │      Type: photo                                      │  │
│ │                                                        │  │
│ │ Captured:     2024-04-07                              │  │
│ │ Type:         PHOTO                                   │  │
│ │ Status:       Verified                                │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ 🛡 HASH VERIFICATION                                  │  │
│ │ Validate integrity and authenticity                   │  │
│ ├────────────────────────────────────────────────────────┤  │
│ │                                                        │  │
│ │ [🔒 SHA-256]                                          │  │
│ │                                                        │  │
│ │ Current Hash                                          │  │
│ │ ┌─────────────────────────────────────────────────┐   │  │
│ │ │ a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0 [📋] │  │  │
│ │ └─────────────────────────────────────────────────┘   │  │
│ │                                                        │  │
│ │ Verify Hash                                           │  │
│ │ [Input field] [Compare]                              │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ 🛡 CHAIN OF CUSTODY                                   │  │
│ │ Evidence handling and verification audit trail        │  │
│ ├────────────────────────────────────────────────────────┤  │
│ │                                                        │  │
│ │ Actions: 0        Last Modified: 2024-04-07          │  │
│ │ ─────────────────────────────────────────────────────  │  │
│ │ [View Full Chain of Custody →]                       │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ ✓ SECURITY & INTEGRITY                               │  │
│ │ Evidence protection status                            │  │
│ ├────────────────────────────────────────────────────────┤  │
│ │                                                        │  │
│ │ [🔒 IMMUTABLE] [📜 AUDIT TRAIL]                      │  │
│ │                                                        │  │
│ │ ┌──────────────────────────────────────────────────┐  │  │
│ │ │ ℹ This evidence is protected by cryptographic   │  │  │
│ │ │   hashing and audit trails.                     │  │  │
│ │ └──────────────────────────────────────────────────┘  │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Typography Hierarchy

### Text Styles

```
HEADLINES (Bold, 24px):
═══════════════════════════════════════════════════════════
  Large titles for major sections

LABELS (Bold, 16px):
─────────────────────────────────────────────────────────
  Card titles, section headers, important info

BODY (Regular, 14px):
  Standard paragraph text and descriptions

SMALL (Regular, 12px):
  Helper text, secondary information, hints

MONOSPACE (13px, Courier New):
  a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
  Hash values and code
```

---

## Interactive Elements

### Buttons

```
PRIMARY (Cyan background):
┌────────────────────────┐
│ 👉 View Chain of Custody │ ElevatedButton
└────────────────────────┘
 Background: #00D4FF
 Text: #0A0E27 (dark)

OUTLINED (Cyan border):
┌────────────────────────┐
│ ⬚ Secondary Action    │ OutlinedButton
└────────────────────────┘
 Border: 1.5px #00D4FF
 Text: #00D4FF

TEXT (Cyan text):
  Minimal Action          TextButton
  Text: #00D4FF
```

### Input Fields

```
┌────────────────────────────────────────────┐
│ 🔍 Search cases...                       │ TextField (focused)
└────────────────────────────────────────────┘
 Background: #0A0E27
 Border: 2px #00D4FF (focused)
 Text: #E0E0E0
```

---

## Responsive Behavior

### Desktop (1200px+):
- Full sidebar visible
- All panels displayed side-by-side
- Optimal for professional forensic tools

### Tablet (768px-1200px):
- Sidebar may collapse or sidebar + content
- Cards maintain professional spacing
- Accessible tab navigation

### Mobile (< 768px):
- Bottom navigation instead of sidebar
- Full-width cards
- Stacked layouts
- Touch-friendly interactions

---

## Animation & Transitions

```
Element Transitions:
- Tab switching: 200ms smooth fade
- Card expansion: 300ms smooth height change
- Color changes: 150ms smooth color transition
- Copy feedback: Instant visual feedback

Hover Effects:
- Cards: Subtle shadow increase
- Buttons: Opacity change
- Text buttons: Color emphasis
```

---

## Dark Mode Considerations

### Contrast Ratios
✓ All text meets WCAG AA standards (4.5:1 minimum)
✓ Status colors distinct for color-blind users
✓ Icons support text labels
✓ No color as sole indicator

### Eye Strain Reduction
✓ No harsh whites (#FFFFFF) - uses #E0E0E0
✓ Cyan accents less harsh than pure white
✓ Proper contrast without over-saturation
✓ Large text areas use softer colors

---

## Implementation Examples

### Using ForensicCard

```dart
ForensicCard(
  title: 'Evidence Details',
  icon: Icons.inventory_2,
  child: Column(
    children: [
      Text('File: evidence.img'),
      Divider(),
      Text('Size: 256 GB'),
    ],
  ),
)

Result:
┌──────────────────────────────┐
│ 📦 Evidence Details          │
├──────────────────────────────┤
│ File: evidence.img           │
│ ────────────────────────────  │
│ Size: 256 GB                 │
└──────────────────────────────┘
```

### Using StatusBadge

```dart
StatusBadge(
  status: 'verified',
  label: 'VERIFIED',
  compact: false,
)

Result:
┌─────────────────────────┐
│ ✓ VERIFIED            │
└─────────────────────────┘
```

---

## Summary

### Professional Features
✅ Dark theme optimized for forensic work
✅ Professional color palette
✅ Clear information hierarchy
✅ Security-focused design elements
✅ Accessibility standards met
✅ Responsive layout
✅ Clean, uncluttered interface
✅ Consistent typography
✅ Professional shadows and borders
✅ Status indicators with icons

### Forensic-Specific
✅ Hash display with monospace font
✅ Verification status badges
✅ Chain of custody integration
✅ Security/integrity indicators
✅ Professional timeline design
✅ Immutable record indicators
✅ Audit trail support

---

*Visual Reference Guide for Forensic UI Redesign*
*Version 1.0 | April 7, 2026*

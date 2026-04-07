# Hash Comparison Feature - Visual Reference Guide

## UI Layout & Components

### 1. Evidence Card (Collapsed State)

```
┌─────────────────────────────────────────────────┐
│ 🖼️  PHOTO                          2026-04-07   │
│                                            ▼     │
│ Description of evidence item                    │
│                                                 │
│ 👆 Hash: a1b2c3d4e5f6g7h8i9j0k1l...         │
└─────────────────────────────────────────────────┘

[Click to expand]
```

### 2. Evidence Card (Expanded State - Part 1)

```
┌─────────────────────────────────────────────────┐
│ 🖼️  PHOTO                          2026-04-07   │
│                                            ▲     │
│ Description of evidence item                    │
│                                                 │
│ 👆 Hash: a1b2c3d4e5f6g7h8i9j0k1l...         │
├─────────────────────────────────────────────────┤
│ 🔐 Manual Hash Verification                    │
│                                                 │
│ Compare hashes to verify evidence integrity:   │
│                                                 │
│ Stored Hash (Original)                         │
│ ┌───────────────────────────────────────────┐ │
│ │ a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8   │ │
│ │ s9t0u1v2w3x4y5z6a7b8c9d0e1f2g3h4i5j │ │
│ ├───────────────────────────────────────────┤ │
│ │ [📋 Copy]                                 │ │
│ └───────────────────────────────────────────┘ │
│                                                 │
│ Enter Hash Value                               │
│ ┌───────────────────────────────────────────┐ │
│ │ 👆 Paste hash to verify (SHA-256 or MD5)  │ │
│ │                                           │ │
│ └───────────────────────────────────────────┘ │
│                                                 │
│ [📋 Copy Input]    [⚖️ Compare Hash]          │
└─────────────────────────────────────────────────┘
```

### 3. Evidence Card (Expanded State - Part 2: After Comparison)

#### Match Result
```
┌─────────────────────────────────────────────────┐
│                                                 │
│ [Previous content...]                           │
│                                                 │
│ ╔════════════════════════════════════════════╗ │
│ ║ ✓ Hash Match - Evidence Integrity Verified║ │
│ ╚════════════════════════════════════════════╝ │
│    (Green background, check icon)              │
│                                                 │
│ ┌───────────────────────────────────────────┐ │
│ │ ℹ️  Hash integrity verified. No tampering   │ │
│ │    detected.                                │ │
│ └───────────────────────────────────────────┘ │
│    (Blue info box)                             │
│                                                 │
└─────────────────────────────────────────────────┘
```

#### Mismatch Result
```
┌─────────────────────────────────────────────────┐
│                                                 │
│ [Previous content...]                           │
│                                                 │
│ ╔════════════════════════════════════════════╗ │
│ ║ ✗ Hash Mismatch - Possible Tampering      ║ │
│ ╚════════════════════════════════════════════╝ │
│    (Red background, warning icon)              │
│                                                 │
│ ┌───────────────────────────────────────────┐ │
│ │ ℹ️  Hash mismatch detected. Evidence may    │ │
│ │    have been altered.                       │ │
│ └───────────────────────────────────────────┘ │
│    (Blue info box)                             │
│                                                 │
└─────────────────────────────────────────────────┘
```

## Color Scheme

### Success State (Match)
```
Background: #4CAF50 (Green)
    RGB: (76, 175, 80)
    Hex: #4CAF50
Text: #1B5E20 (Dark Green)
Icon: Check Circle (Material Icons)
```

### Error State (Mismatch)
```
Background: #FFEEEE (Light Red)
    RGB: (255, 238, 238)
    Hex: #FFEEEE
Border: #F44336 (Red)
    RGB: (244, 67, 51)
Text: #C62828 (Dark Red)
Icon: Warning Amber (Material Icons)
```

### Info Box
```
Background: #E3F2FD (Light Blue)
    RGB: (227, 242, 253)
    Hex: #E3F2FD
Text: #1565C0 (Dark Blue)
Icon: Info (Material Icons)
```

### Hash Display
```
Background: #F5F5F5 (Light Gray)
Text: #2C3E50 (Dark Gray)
Font: Monospace (Courier)
Size: 11pt
Letter-spacing: 0.5pt
```

## Typography

### Headers
```
"Manual Hash Verification"
Size: 16pt
Weight: Bold
Color: #333333
```

### Labels
```
"Stored Hash (Original)"
"Enter Hash Value"
Size: 12pt
Weight: Semibold (w600)
Color: #666666
```

### Messages
```
"✓ Hash Match - Evidence Integrity Verified"
Size: 14pt
Weight: Bold
Color: #1B5E20 (success) or #C62828 (error)
```

### Hash Text
```
"a1b2c3d4e5f6g7h8..."
Size: 11pt
Font: Monospace
Color: #2C3E50
Line-height: 1.4
```

## Interactive Elements

### Buttons

#### Primary Button (Compare Hash)
```
┌─────────────────────┐
│ ⚖️  Compare Hash    │  (when enabled)
└─────────────────────┘
Background: #1976D2 (Blue)
Text: White
Padding: 12px horizontal, 8px vertical

┌─────────────────────┐
│ ⏳ Comparing...     │  (while comparing)
└─────────────────────┘
Background: #1976D2 (Blue)
Spinner: Loading animation

┌─────────────────────┐
│ ⚖️  Compare Hash    │  (disabled/invalid)
└─────────────────────┘
Background: #CCCCCC (Gray)
Text: #666666 (Muted)
```

#### Secondary Button (Copy)
```
┌──────────────────────┐
│ 📋 Copy             │
└──────────────────────┘
Background: #E0E0E0 (Light Gray)
Text: #333333 (Black)
Border: 1px #CCCCCC
```

#### Icon Button (Clear)
```
┌─┐
│X│ Clear input field
└─┘
Icon: Close (Material Icons)
Color: #999999
```

## Text Input

### Hash Input Field
```
┌────────────────────────────────────────────────┐
│ 👆  Paste hash to verify (SHA-256 or MD5)    [X] │
└────────────────────────────────────────────────┘
Border: 1px solid #CCCCCC (when not focused)
Border: 2px solid #1976D2 (when focused)
Background: #FFFFFF
Font: System font
Size: 14pt
Padding: 12px
Height: 48px
```

### Error Display
```
┌────────────────────────────────────────────────┐
│ 👆  Paste hash to verify (SHA-256 or MD5)    [X] │
└────────────────────────────────────────────────┘
❌ Invalid hash format. SHA-256 should be 64 hex
   characters, MD5 should be 32.

Error text: #F44336 (Red)
Size: 12pt
Below field with 4px gap
```

## Copy Feedback

### Snackbar Notification
```
╔═══════════════════════════════════════════════╗
║ ✓ Hash copied to clipboard                   ║
╚═══════════════════════════════════════════════╝
Duration: 2 seconds
Position: Bottom of screen
Background: #323232 (Dark Gray)
Text: White
Icon: Check
```

## Spacing & Layout

### Container Padding
```
Outer margin: 16px (horizontal), 12px (vertical)
Inner padding: 16px (all sides)
Content gap: 16px
Section gap: 12px
Element gap: 8px
```

### Hash Display Container
```
┌──────────────────────────────────────────┐
│  Stored Hash (Original)     [Label: 12pt]│
│                             [Gap: 8px]   │
│  ┌──────────────────────────────────────┐│
│  │ a1b2c3d4e5f6g7h8...   [Monospace]    ││
│  │                                      ││
│  │ [📋 Copy Button]                     ││
│  └──────────────────────────────────────┘│
│                                          │
└──────────────────────────────────────────┘
```

## Icons Used

| Purpose | Icon | Color |
|---------|------|-------|
| Verify | verified_user | #1976D2 |
| Hash Input | fingerprint | #666666 |
| Copy | content_copy | #333333 |
| Clear | close | #999999 |
| Expand | expand_more | #999999 |
| Collapse | expand_less | #999999 |
| Success | check_circle | #4CAF50 |
| Warning | warning_amber | #F44336 |
| Info | info | #1565C0 |
| Compare | compare | White (on blue) |
| Loading | circular_progress | White (animated) |

## Responsive Design Notes

### Phone (< 600px)
- Full width input fields
- Buttons stack vertically or wrap
- Touch targets: 48px minimum height
- Font size: 14pt (readable on small screens)

### Tablet (600-900px)
- Side-by-side buttons
- Wider hash display area
- Improved whitespace
- Font size: 14-16pt

### Desktop (> 900px)
- Maximum width: 800px (centered)
- Spacious layout
- Side-by-side sections possible
- Font size: 16pt

## Animation & Transitions

### Expand/Collapse
```
Duration: 300ms
Curve: EaseInOut
Effect: Height transition + opacity fade
```

### Compare Button Loading
```
Duration: Loop
Curve: Linear
Effect: Circular progress spinner
Speed: Moderate (2s per rotation)
```

### Result Display
```
Duration: 300ms
Curve: EaseIn
Effect: Fade in + slight scale (0.95 → 1.0)
```

### Copy Feedback
```
Duration: 2 seconds
Effect: Snackbar slide up + fade out
```

## Accessibility

### Touch Targets
- Minimum height: 48px
- Minimum width: 48px
- Minimum tap distance: 48px

### Color Contrast
- Text on background: 4.5:1 (AA standard)
- Text on background (large): 3:1
- Icons: Same as text requirements

### Semantic Labels
- Input fields: Labeled clearly
- Buttons: Text + icon combination
- Status messages: "✓" and "✗" symbols
- Error messages: Prefixed with icon

### Keyboard Navigation
- Tab order: Logical flow (top to bottom, left to right)
- Enter key: Activates compare button
- Esc key: Clears input (optional)
- Focus indicators: Visible 2px border

---

**This guide provides the complete visual specification for implementing or modifying the hash comparison feature UI.**

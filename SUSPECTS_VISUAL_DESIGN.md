# 🎨 Suspect Feature - Visual Design Overview

## 📐 UI Layout Diagrams

### 1. ADD SUSPECT DIALOG

```
┌─────────────────────────────────────────────────────┐
│  Add Suspect Details              [X]               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  │        📷 IMAGE PREVIEW (180px)             │   │
│  │                                             │   │
│  │    (Photo displays here when selected)      │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ [Take Photo] [Upload] [Remove]              │   │
│  └─────────────────────────────────────────────┘   │
│  (Scrollable horizontally if needed)               │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ 👤 FORM SECTION (Light Blue Background)    │   │
│  ├─────────────────────────────────────────────┤   │
│  │                                             │   │
│  │  Suspect Name *                             │   │
│  │  ┌─────────────────────────────────────┐   │   │
│  │  │                                     │   │   │
│  │  └─────────────────────────────────────┘   │   │
│  │                                             │   │
│  │  Phone Number                               │   │
│  │  ┌─────────────────────────────────────┐   │   │
│  │  │                                     │   │   │
│  │  └─────────────────────────────────────┘   │   │
│  │                                             │   │
│  │  Last Known Location                        │   │
│  │  ┌─────────────────────────────────────┐   │   │
│  │  │                                     │   │   │
│  │  └─────────────────────────────────────┘   │   │
│  │                                             │   │
│  │  Status:  [Wanted ▼]                        │   │
│  │  Options: Wanted, Arrested, Released...     │   │
│  │                                             │   │
│  │  Physical Description *                     │   │
│  │  ┌─────────────────────────────────────┐   │   │
│  │  │                                     │   │   │
│  │  │  (Multi-line text area)             │   │   │
│  │  │                                     │   │   │
│  │  └─────────────────────────────────────┘   │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  * = Required fields                                │
│                                                     │
├─────────────────────────────────────────────────────┤
│           [Cancel]         [Save Suspect]           │
└─────────────────────────────────────────────────────┘
```

**Color Scheme:**
- Image Border: Colors.blue[800]
- Form Background: Colors.blue[50]
- Button (Take): Colors.deepOrange
- Button (Upload): Colors.blue[800]
- Button (Remove): Colors.red[400]
- Save Button: Colors.blue[800]

---

### 2. SUSPECT LIST VIEW

```
┌──────────────────────────────────────────────────┐
│  Suspects - Case: Homicide Investigation      [☁]│
├──────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │ [👤]  John Doe                    [⋯]    │   │  Card 1
│  │        📍 Downtown, Main St.             │   │
│  │        [Wanted] [📸 Photo]               │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │ [👤]  Jane Smith                  [⋯]    │   │  Card 2
│  │        📱 (555) 123-4567                 │   │
│  │        [Arrested]                        │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │ [📸] Michael Brown               [⋯]     │   │  Card 3
│  │        Investigation Ongoing             │   │
│  │        [Investigation] [📸 Photo]        │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│                                                  │
│                                   [+] Button     │
│                                 (Floating)       │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Card Elements:**
- Avatar: 24px circular (photo or person icon)
- Name: 16px bold black
- Info: 12px grey (location/phone)
- Badges: Status + Photo indicator
- Menu: Vertical dot menu [⋯]

**Badge Colors:**
- Status: Orange background (Colors.orange[100])
- Photo: Blue background (Colors.blue[100])

---

### 3. SUSPECT DETAIL VIEW

```
┌─────────────────────────────────────────────────────┐
│                                                     │  Gradient
│  ═════════════════════════════════════════════════  │  Header
│  │                                                 │  (Blue 800-600)
│  │  John Doe                                       │
│  │  [Suspect Profile]                              │
│  │                                                 │
│  ═════════════════════════════════════════════════  │
├─────────────────────────────────────────────────────┤
│                                                     │
│     ┌─────────────────────────────────────┐        │
│     │                                     │        │
│     │                                     │        │
│     │        FULL PHOTO (250px)           │        │
│     │                                     │        │
│     │         Display with                │        │
│     │         shadow effect               │        │
│     │                                     │        │
│     └─────────────────────────────────────┘        │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ 📋 Details:                                 │   │
│  ├─────────────────────────────────────────────┤   │
│  │                                             │   │
│  │  Name: John Doe                             │   │
│  │  Phone: +1 (555) 123-4567                  │   │
│  │  Location: Downtown, Main Street            │   │
│  │  Status: Wanted                             │   │
│  │  Description: 6ft tall, athletic build...  │   │
│  │  Added: 2026-02-02 14:30:00                │   │
│  │  ID: 1738525400000                         │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
├─────────────────────────────────────────────────────┤
│            [Close]        [Generate QR]             │
└─────────────────────────────────────────────────────┘
```

**Features:**
- Gradient header with suspect name
- Large photo (250px) with shadow
- Formatted details section
- Info box with styled fields
- Action buttons at bottom

---

### 4. FORM FIELDS IN DETAIL

```
┌─ SUSPECT NAME -──────────────────────────┐
│ [👤]                                      │
│ ┌─────────────────────────────────────┐  │
│ │ Enter suspect's full name           │  │
│ └─────────────────────────────────────┘  │
│ * Required field                          │
└───────────────────────────────────────────┘

┌─ PHONE NUMBER ────────────────────────────┐
│ [📱]                                      │
│ ┌─────────────────────────────────────┐  │
│ │ +1 (555) 123-4567                  │  │
│ └─────────────────────────────────────┘  │
│ Optional field (contacts can use this)    │
└───────────────────────────────────────────┘

┌─ LOCATION ────────────────────────────────┐
│ [📍]                                      │
│ ┌─────────────────────────────────────┐  │
│ │ Downtown Market, Main Street        │  │
│ └─────────────────────────────────────┘  │
│ Optional field (last known location)      │
└───────────────────────────────────────────┘

┌─ STATUS ──────────────────────────────────┐
│ [🏷️]                                      │
│ ┌─────────────────────────────────────┐  │
│ │ Wanted                         [v]  │  │
│ ├─────────────────────────────────────┤  │
│ │ • Wanted                            │  │
│ │ • Arrested                          │  │
│ │ • Under Investigation               │  │
│ │ • Released                          │  │
│ │ • Deceased                          │  │
│ └─────────────────────────────────────┘  │
│ Dropdown selection (defaults to Wanted)   │
└───────────────────────────────────────────┘

┌─ PHYSICAL DESCRIPTION ────────────────────┐
│ [📋]                                      │
│ ┌─────────────────────────────────────┐  │
│ │ 6 feet tall                         │  │
│ │ Athletic build                      │  │
│ │ Tattoo on right arm                 │  │
│ │ Scar on left cheek                  │  │
│ └─────────────────────────────────────┘  │
│ * Required field (detailed identification)│
└───────────────────────────────────────────┘
```

---

### 5. PHOTO BUTTONS STATE

```
INITIAL STATE (No Photo):
┌──────────────────────────────────────┐
│  [Take Photo]  [Upload]              │
│  Orange         Blue                 │
└──────────────────────────────────────┘

WITH PHOTO SELECTED:
┌──────────────────────────────────────┐
│  [Take Photo]  [Upload]  [Remove]   │
│  Orange        Blue       Red        │
└──────────────────────────────────────┘

IMAGE PREVIEW STATES:

1. Empty State:
   ┌───────────────────┐
   │                   │
   │   📷 (large)      │
   │                   │
   │ Tap to add        │
   │ suspect photo     │
   │                   │
   └───────────────────┘

2. Photo Selected:
   ┌───────────────────┐
   │                   │
   │ [Photo Preview]   │
   │ (180px height)    │
   │                   │
   └───────────────────┘
```

---

### 6. STATUS BADGE COLORS

```
Status Badge Display in List:

Wanted:
┌─────────────┐
│   Wanted    │  Orange background, Orange text
└─────────────┘

Arrested:
┌─────────────┐
│  Arrested   │  Orange background, Orange text
└─────────────┘

Investigation:
┌──────────────────┐
│ Investigation    │  Orange background, Orange text
└──────────────────┘

Released:
┌─────────────┐
│  Released   │  Orange background, Orange text
└─────────────┘

Deceased:
┌─────────────┐
│  Deceased   │  Orange background, Orange text
└─────────────┘
```

---

### 7. MENU OPTIONS (⋯ Icon)

```
Tap ⋯ button:

┌──────────────────────────┐
│ 👁️  View Details        │  See full profile
├──────────────────────────┤
│ 🔲 Generate QR          │  Create QR code
├──────────────────────────┤
│ 🗑️  Delete              │  Remove suspect
└──────────────────────────┘

Colors:
- View Details: Default icon color
- Generate QR: Default icon color
- Delete: Red text/icon
```

---

### 8. FLOW DIAGRAM

```
USER INTERACTION FLOW:

┌─────────────────┐
│ Suspects Screen │
└────────┬────────┘
         │
         ├─→ Tap FAB [+] → ┌──────────────┐
         │                 │ Add Dialog   │
         │                 └──────┬───────┘
         │                        │
         │                        ├─→ Take Photo (Camera)
         │                        ├─→ Upload (Gallery)
         │                        ├─→ Fill Form
         │                        ├─→ Save → Added!
         │                        │
         │                        └─→ Cancel
         │
         ├─→ Tap Suspect Card → ┌──────────────┐
         │                       │ Detail View  │
         │                       └──────┬───────┘
         │                              │
         │                              ├─→ Generate QR
         │                              ├─→ Close
         │                              │
         │                              └─→ Back to List
         │
         ├─→ Tap ⋯ Menu → ┌──────────────────┐
         │                 │ Menu Options    │
         │                 └────────┬────────┘
         │                          │
         │                          ├─→ View Details
         │                          ├─→ Generate QR
         │                          ├─→ Delete
         │                          │
         │                          └─→ Dismissed
         │
         └─→ Tap ☁️ Icon → ┌──────────────────┐
                             │ Storage Dialog  │
                             └────────┬────────┘
                                      │
                                      ├─→ Manual Backup
                                      ├─→ Cleanup
                                      │
                                      └─→ Close
```

---

### 9. RESPONSIVE DESIGN

```
PORTRAIT MODE (320-480px):
┌─────────────┐
│  AppBar     │
├─────────────┤
│             │
│  Card 1     │  Full width
│  (Full)     │
│             │
├─────────────┤
│             │
│  Card 2     │  Full width
│  (Full)     │
│             │
├─────────────┤
│  [FAB +]    │
└─────────────┘

LANDSCAPE MODE (600-800px):
┌──────────────────────┐
│      AppBar          │
├──────────────────────┤
│      │      │      │ │
│ Card │ Card │ Card │ │  Multiple items
│  1   │  2   │  3   │ │  visible at once
│      │      │      │ │
├──────────────────────┤
│      [FAB +]         │
└──────────────────────┘

TABLET MODE (800px+):
┌────────────────────────────┐
│          AppBar            │
├────────────────────────────┤
│      │      │      │      │
│ Card │ Card │ Card │ Card │  4+ items
│  1   │  2   │  3   │  4   │  per row
│      │      │      │      │
├────────────────────────────┤
│          [FAB +]           │
└────────────────────────────┘
```

---

## 🎨 Color Palette

### Primary Colors:
```
Primary Blue:       #1565C0  (Colors.blue[800])
Light Blue:         #E3F2FD  (Colors.blue[50])
Blue 100:           #BBDEFB  (Colors.blue[100])
Deep Orange:        #FF5722  (Colors.deepOrange)
Orange 400:         #FFA726  (Colors.orange[400])
Orange 100:         #FFE0B2  (Colors.orange[100])
Red 400:            #EF5350  (Colors.red[400])
```

### Grayscale:
```
Dark Gray:          #333333  (Text)
Gray 600:           #757575  (Secondary text)
Gray 500:           #9E9E9E  (Hint text)
Gray 400:           #BDBDBD  (Borders)
Gray 200:           #EEEEEE  (Background)
Gray 100:           #F5F5F5  (Light background)
White:              #FFFFFF  (Surface)
```

---

## 📏 Sizing Reference

```
Avatar (List):              24px radius
Image Preview (Dialog):     180px height
Image Display (Detail):     250px height
Icon Size (Buttons):        18px
Icon Size (Menu):           20px
Icon Size (Empty State):    40-60px

Font Sizes:
├─ Header:                  24px
├─ Title:                   16px
├─ Label:                   14px
├─ Body:                    13px
├─ Caption:                 12px
└─ Small:                   11px

Padding/Spacing:
├─ Dialog:                  16px
├─ Sections:                12px
├─ Fields:                  12px
├─ Buttons:                 8px
├─ List Items:              8px vertical
└─ List Items:              12px horizontal
```

---

## ✨ Visual Enhancements

### Shadows & Elevation:
```
Cards:                      elevation: 3
Buttons:                    elevation: 2
Detail View:                elevation: 4
Photo Container:            BoxShadow with blur: 8
```

### Border Radius:
```
Dialogs:                    12px
Cards:                      12px
Buttons:                    8px (default)
Containers:                 8-12px
Image Preview:              10px (inner), 12px (outer)
Avatars:                    Circular (24px radius)
```

### Gradients:
```
Detail View Header:         Blue[800] → Blue[600]
                            TopLeft → BottomRight
```

---

This is your complete visual design system for the enhanced suspect feature! 🎨

**Version**: 2.0  
**Status**: ✅ Deployed  
**Date**: February 2, 2026

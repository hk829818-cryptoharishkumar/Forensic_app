# Manual Hash Comparison Feature

## Overview

The Manual Hash Comparison feature enables forensic investigators to verify evidence integrity by comparing stored SHA-256/MD5 hashes with externally obtained hash values, similar to tools like FTK (Forensic Toolkit).

## Features

### ✅ Implemented Functionality

1. **Expandable Evidence Cards**
   - Click on evidence items to expand and reveal hash comparison section
   - Clean UI with expand/collapse icons
   - Visual feedback with divider separator

2. **Hash Input Interface**
   - Text field for entering hash values to compare
   - Support for SHA-256 (64 characters) and MD5 (32 characters) hashes
   - Hint text indicating supported formats
   - Clear button (X) to reset input

3. **Hash Display**
   - Read-only display of stored hash (original)
   - Monospace font for clarity (important for forensic work)
   - Horizontally scrollable for long hashes
   - "Copy" button to copy hash to clipboard

4. **Comparison Logic**
   - Normalizes both hashes:
     - Converts to lowercase
     - Strips all whitespace
   - Compares normalized values
   - Supports both SHA-256 and MD5

5. **Result Display**
   - **Match Result**: Green background with check icon
     - Message: "✓ Hash Match - Evidence Integrity Verified"
   - **Mismatch Result**: Red background with warning icon
     - Message: "✗ Hash Mismatch - Possible Tampering"
   - Additional context message below result

6. **Validation**
   - Empty input validation: "Please enter a hash value"
   - Format validation: "Invalid hash format. SHA-256 should be 64 hex characters, MD5 should be 32."
   - Real-time error display in text field

7. **User Experience**
   - Copy buttons for both stored and input hashes
   - Loading state during comparison (500ms delay for visual feedback)
   - Success/error snackbars when copying
   - Info box with interpretation of results

## File Structure

```
lib/
├── widgets/
│   └── hash_comparison_widget.dart       # New widget component
└── screens/
    └── case_detail_screen.dart           # Updated with hash comparison
```

## Code Architecture

### HashComparisonWidget (lib/widgets/hash_comparison_widget.dart)

**Class**: `HashComparisonWidget` (StatefulWidget)

**Key Methods**:
- `_normalizeHash()`: Converts hash to lowercase and removes whitespace
- `_isValidHashFormat()`: Validates SHA-256 (64 chars) or MD5 (32 chars) format
- `_compareHash()`: Executes comparison with validation
- `_copyStoredHash()`: Copies original hash to clipboard
- `_copyInputHash()`: Copies user input hash to clipboard
- `_buildHashDisplay()`: Builds monospace hash display with copy button
- `_buildResultDisplay()`: Renders comparison result with color coding

**Properties**:
- `storedHash`: Original SHA-256 hash from database
- `_isComparing`: Loading state during comparison
- `_comparisonResult`: Result message string
- `_isMatch`: Boolean match result
- `_validationError`: Error message for validation

### _EvidenceDetailCard (lib/screens/case_detail_screen.dart)

**Purpose**: Expandable evidence display with hash comparison integration

**State**:
- `_isExpanded`: Tracks expansion state

**Behavior**:
- Collapses to show brief evidence info (type, description, hash preview)
- Expands to show full details including HashComparisonWidget
- Divider separates collapsed and expanded sections

## Usage

### For Investigators

1. Navigate to Case Details
2. Locate the Evidence section
3. Click on an evidence item to expand it
4. Scroll to "Manual Hash Verification" section
5. Compare your external hash value:
   - Copy the stored hash (Original) if needed
   - Paste or enter the hash to compare in the input field
   - Click "Compare Hash" button
   - Review the result (match or mismatch)

### Example Workflow

```
Scenario: Verify evidence from external forensic tool (e.g., FTK)

1. Evidence captured in app: 
   - SHA-256: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1

2. Same file analyzed in FTK produces:
   - SHA-256: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1

3. Investigator enters FTK hash in comparison widget
4. Result: ✓ Hash Match - Evidence Integrity Verified
5. Case file note: "Hash verified against external forensic tool"
```

## Validation Rules

| Input | Result | Message |
|-------|--------|---------|
| Empty | Error | "Please enter a hash value" |
| "abc" (3 chars) | Error | "Invalid hash format..." |
| "zzzzz..." (non-hex) | Error | "Invalid hash format..." |
| "a1b2c3d4..." (64 hex) | Valid | Comparison proceeds |
| "a1b2c3d4..." (32 hex) | Valid | Comparison proceeds |

## Integration Points

### CaseDetailScreen Changes

1. **Import Added**:
   ```dart
   import '../widgets/hash_comparison_widget.dart';
   ```

2. **Evidence Display Updated**:
   - Changed from simple Container to `_EvidenceDetailCard` widget
   - Maintains same UI for collapsed state
   - Adds expandable section with hash comparison

3. **New Classes Added**:
   - `_EvidenceDetailCard` (StatefulWidget)
   - `_EvidenceDetailCardState` (State implementation)

## UI/UX Design

### Colors & Styling
- **Match Result**: Green (#4CAF50) with check icon
- **Mismatch Result**: Red (#F44336) with warning icon
- **Hash Display**: Monospace font, light gray background (#F5F5F5)
- **Input Field**: Standard Material TextField with fingerprint icon

### Typography
- Hashes: monospace font, 11pt (precision)
- Labels: 12pt semibold (readability)
- Result messages: 14pt bold (prominence)

### Spacing
- Consistent 16px padding/margins
- 12px gaps between sections
- 8px internal spacing within containers

## Security Considerations

1. **Hash Display**: Shows full hash for verification (not truncated in expansion)
2. **Case Sensitivity**: Normalized to lowercase for comparison
3. **Whitespace Handling**: Stripped to accommodate various paste formats
4. **Input Validation**: Strict format checking before comparison

## Testing Scenarios

### Positive Tests
- [ ] Matching SHA-256 hashes display green success
- [ ] Matching MD5 hashes display green success
- [ ] Hash with mixed case normalizes correctly
- [ ] Hash with spaces normalizes correctly
- [ ] Copy buttons work for both hashes

### Negative Tests
- [ ] Empty input shows error message
- [ ] Invalid length shows error
- [ ] Non-hex characters show error
- [ ] Mismatched hashes show red warning
- [ ] Clear button resets state

### Edge Cases
- [ ] Very long hash (>100 chars) scrolls horizontally
- [ ] Multiple comparisons in same session
- [ ] Rapid expand/collapse toggles
- [ ] Copy button during comparison

## Future Enhancements

1. **Side-by-Side Comparison**
   - Highlight differences between hashes
   - Character-by-character diff view

2. **Hash History**
   - Track previous comparisons for evidence
   - Export comparison results

3. **Hash Algorithm Detection**
   - Auto-detect SHA-1, SHA-256, MD5, etc.
   - Visual indicator of algorithm

4. **Batch Verification**
   - Compare multiple hashes at once
   - Import from file/CSV

5. **Forensic Tool Integration**
   - Direct FTK import
   - Comparison templates for common tools

## Forensic Tool Compatibility

The feature is designed to work with hashes from:
- **FTK (Forensic Toolkit)** - Industry standard
- **EnCase** - Leading forensic software
- **AccessData Registry Viewer**
- **NIST NSRL** - Known file databases
- **Any file hashing utility** (sha256sum, md5sum, etc.)

## Compliance

✅ Maintains chain of custody with read-only stored hash
✅ Audit trail through comparison logging
✅ No modification of original evidence data
✅ Forensic best practices: verify integrity regularly

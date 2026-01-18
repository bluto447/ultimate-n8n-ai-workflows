# Google Sheets Schema

Database schema for the Second Brain system.

## Overview

The system uses a single Google Spreadsheet with multiple sheets (tabs):

| Sheet | Purpose |
|-------|---------|
| Log | Audit trail of all captures |
| PERSON | People-related notes |
| PROJECT | Project and task notes |
| IDEA | Creative ideas and insights |
| ADMIN | Administrative items |
| INBOX | Uncategorized items |

## Sheet: Log (Audit Trail)

Central log of all captured items for tracking and reporting.

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| ID | String | Unique identifier | `SB-1705012345678` |
| Timestamp | DateTime | When captured | `2025-01-12T10:30:00Z` |
| Summary | String | Brief summary | `Call mom on Sunday` |
| Routed To | String | Category assigned | `ADMIN` |
| Confidence | Number | Classification confidence (0-1) | `0.95` |
| Needs Review | Boolean | Low confidence flag | `false` |
| Fixed | Boolean | If reclassified via /fix | `false` |
| Original Category | String | Category before fix (if fixed) | `INBOX` |

## Category Sheets (PERSON, PROJECT, IDEA, ADMIN, INBOX)

All category sheets share the same schema:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| ID | String | Unique identifier | `SB-1705012345678` |
| Timestamp | DateTime | When captured | `2025-01-12T10:30:00Z` |
| Raw Input | String | Original text/transcription | `remind me to call mom sunday` |
| Summary | String | Cleaned summary | `Call mom on Sunday` |
| Category | String | Category name | `ADMIN` |
| Confidence | Number | Classification confidence | `0.95` |
| Entities | JSON String | Extracted entities | `["mom", "Sunday"]` |
| Next Action | String | Actionable next step (or empty) | `Call mom on Sunday` |
| Needs Review | Boolean | Low confidence flag | `false` |
| Input Type | String | How it was captured | `text` or `voice` |
| Status | String | Item status | `active` or `archived` |

## Data Types

### ID Format
- Format: `SB-{timestamp_ms}`
- Example: `SB-1705012345678`
- Generated at capture time using JavaScript `Date.now()`

### Timestamp Format
- ISO 8601 format
- Example: `2025-01-12T10:30:00.000Z`
- Timezone: UTC

### Entities Format
- JSON array stored as string
- Example: `["Sarah", "Austin", "pottery"]`
- Parse with `JSON.parse()` when reading

### Confidence Score
- Range: 0.0 to 1.0
- 0.9-1.0: High confidence
- 0.6-0.9: Medium confidence
- < 0.6: Low confidence (triggers review)

### Status Values
- `active`: Current item
- `archived`: Completed or dismissed

## Best Practices

### Column Order
Keep columns in the order shown above for consistency with workflow mappings.

### Data Validation
Consider adding Google Sheets data validation:
- Category: Dropdown with valid values
- Confidence: Number between 0 and 1
- Status: Dropdown with `active`, `archived`

### Conditional Formatting
Useful rules to add:
- Highlight rows where `Needs Review` = `true`
- Color-code by category
- Highlight items older than 7 days with no action

### Archiving
Periodically archive old entries:
1. Filter items older than 30 days with `Status` = `active`
2. Change `Status` to `archived`
3. Optionally move to a separate "Archive" sheet

## Example Data

### Log Sheet
| ID | Timestamp | Summary | Routed To | Confidence | Needs Review | Fixed | Original Category |
|----|-----------|---------|-----------|------------|--------------|-------|-------------------|
| SB-1705012345678 | 2025-01-12T10:30:00Z | Call mom on Sunday | ADMIN | 0.95 | false | false | |
| SB-1705012345679 | 2025-01-12T11:15:00Z | Sarah interested in pottery | PERSON | 0.92 | false | false | |
| SB-1705012345680 | 2025-01-12T14:00:00Z | Slack summarizer tool idea | IDEA | 0.88 | false | true | PROJECT |

### PERSON Sheet
| ID | Timestamp | Raw Input | Summary | Category | Confidence | Entities | Next Action | Needs Review | Input Type | Status |
|----|-----------|-----------|---------|----------|------------|----------|-------------|--------------|------------|--------|
| SB-1705012345679 | 2025-01-12T11:15:00Z | Had coffee with Sarah today she mentioned shes thinking about moving to Austin and is really into pottery now | Sarah considering Austin move, interested in pottery | PERSON | 0.92 | ["Sarah","Austin","pottery"] | | false | voice | active |

## Querying Tips

### Google Sheets QUERY Function
```
=QUERY(Log!A:H, "SELECT * WHERE E < 0.6", 1)
```
Returns all low-confidence items.

### Filter by Date
```
=QUERY(Log!A:H, "SELECT * WHERE B >= date '2025-01-01'", 1)
```

### Count by Category
```
=QUERY(Log!A:H, "SELECT D, COUNT(A) GROUP BY D", 1)
```

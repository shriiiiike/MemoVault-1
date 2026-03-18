# MemoVault - Mobile App Interface Design

## App Overview

MemoVault is a personal memo/journal application that allows users to create, organize, and manage text entries with a tag-based categorization system. The app follows iOS Human Interface Guidelines (HIG) and is designed for one-handed use in portrait orientation (9:16).

## Screen List

| Screen | Route | Description |
|--------|-------|-------------|
| Home (Entries List) | `(tabs)/index` | Main screen showing all entries with search and filter |
| Tags | `(tabs)/tags` | Tag management screen |
| Settings | `(tabs)/settings` | App settings including theme toggle |
| Entry Detail | `entry/[id]` | Full view of a single entry (card presentation) |
| Add/Edit Entry | `add-entry` | Modal form to create or edit an entry |

## Primary Content and Functionality

### Home Screen (Entries List)
- **Header**: App title "MemoVault" with search icon
- **Search Bar**: Expandable search bar to filter entries by title/content
- **Tag Filter**: Horizontal scrollable tag chips to filter by tag
- **Entry Cards**: FlatList of entry cards showing:
  - Title (bold, 1 line)
  - Content preview (2 lines, muted text)
  - Tags (small colored chips)
  - Date (relative time, e.g., "2 hours ago")
- **FAB (Floating Action Button)**: Bottom-right "+" button to add new entry
- **Empty State**: Illustration with "No entries yet" message

### Tags Screen
- **Header**: "Tags" title
- **Tag List**: FlatList of tags with:
  - Color indicator dot
  - Tag name
  - Entry count badge
  - Swipe to delete
- **Add Tag**: Button at top to create new tag (inline text input)

### Settings Screen
- **Header**: "Settings" title
- **Theme Section**: Toggle between Light/Dark mode
- **About Section**: App version info
- **Data Section**: Export/Clear data options

### Entry Detail Screen
- **Navigation**: Back button (chevron left)
- **Title**: Large bold title
- **Tags**: Horizontal tag chips
- **Date**: Created/Updated timestamps
- **Content**: Full text content (scrollable)
- **Actions**: Edit button (top-right), Delete button

### Add/Edit Entry (Modal)
- **Header**: "New Entry" or "Edit Entry" with Cancel/Save buttons
- **Title Input**: Large text input for title
- **Content Input**: Multi-line text area for content
- **Tag Selector**: Horizontal scrollable tag chips (toggle selection)
- **Keyboard**: Auto-focus on title, keyboard-aware scroll

## Key User Flows

### Create Entry Flow
1. User taps "+" FAB on Home screen
2. Modal slides up with empty form
3. User types title and content
4. User optionally selects tags
5. User taps "Save" button
6. Modal dismisses, entry appears in list

### View/Edit Entry Flow
1. User taps entry card on Home screen
2. Entry detail screen slides in (card presentation)
3. User reads full content
4. User taps "Edit" button (top-right)
5. Edit modal opens with pre-filled data
6. User modifies and saves

### Search & Filter Flow
1. User taps search icon on Home screen
2. Search bar expands with keyboard
3. User types query, list filters in real-time
4. User can also tap tag chips to filter by tag
5. Combined search + tag filter supported

### Tag Management Flow
1. User navigates to Tags tab
2. User taps "Add Tag" to create new tag
3. User types tag name, selects color
4. User can swipe left on tag to delete
5. Deleting a tag removes it from all entries

## Color Choices

| Token | Light | Dark | Purpose |
|-------|-------|------|---------|
| primary | `#5B5FC7` | `#7B7FE0` | Main accent (indigo/purple) |
| background | `#FFFFFF` | `#121214` | Screen backgrounds |
| surface | `#F4F4F8` | `#1C1C1F` | Cards, elevated surfaces |
| foreground | `#1A1A2E` | `#E8E8ED` | Primary text |
| muted | `#6E6E80` | `#8E8E9A` | Secondary text |
| border | `#E0E0E8` | `#2C2C35` | Borders, dividers |
| success | `#34C759` | `#30D158` | Success states |
| warning | `#FF9500` | `#FFB340` | Warning states |
| error | `#FF3B30` | `#FF453A` | Error/delete states |

## Tag Colors (Predefined Palette)

| Name | Color |
|------|-------|
| Blue | `#007AFF` |
| Green | `#34C759` |
| Orange | `#FF9500` |
| Red | `#FF3B30` |
| Purple | `#AF52DE` |
| Teal | `#5AC8FA` |
| Pink | `#FF2D55` |
| Yellow | `#FFCC00` |

## Typography

- **Screen Titles**: 34px bold (iOS Large Title style)
- **Section Headers**: 20px semibold
- **Card Titles**: 17px semibold
- **Body Text**: 15px regular
- **Caption/Meta**: 13px regular, muted color

## Layout Principles

- All screens use `ScreenContainer` for safe area handling
- Tab bar with 3 tabs: Home, Tags, Settings
- Entry cards have 16px horizontal padding, 12px vertical spacing
- Consistent 16px edge padding on all screens
- Bottom FAB positioned 16px from right edge, above tab bar

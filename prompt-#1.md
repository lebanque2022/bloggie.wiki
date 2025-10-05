# Bird Detection Archive System - Complete Project Specification

## Project Overview
Create a bird detection video archive system with authentication, filtering, and video playback capabilities.

## Tech Stack
- React + TypeScript + Vite
- Tailwind CSS with design system
- Supabase (Lovable Cloud) for backend
- React Router for navigation
- shadcn/ui components

## Database Schema

### Tables Required:

1. **profiles**
   - id (uuid, references auth.users)
   - username (text)
   - created_at (timestamp)
   - RLS: viewable by everyone, users can insert/update their own

2. **bird_object_detections**
   - id (uuid, primary key)
   - video_id (text, not null)
   - timestamp_seconds (integer, not null)
   - species (text, not null)
   - confidence (numeric, nullable)
   - bracelet_id (text, nullable)
   - notes (text, nullable)
   - user_id (uuid, nullable)
   - created_at, updated_at (timestamps)
   - RLS: anyone can view/create, users can update/delete their own

3. **saved_filters**
   - id (uuid, primary key)
   - user_id (uuid, not null)
   - name (text, not null)
   - filters (jsonb, not null)
   - created_at, updated_at (timestamps)
   - RLS: users can only CRUD their own

4. **viewed_segments**
   - id (uuid, primary key)
   - video_id (text, not null)
   - user_id (uuid, nullable)
   - start_time, end_time (integer, not null)
   - viewed_at (timestamp)
   - RLS: users can view/insert/delete their own or null user_id entries

### Database Functions:
- update_saved_filters_updated_at() trigger
- update_bird_detections_updated_at() trigger
- handle_new_user() trigger for auto-creating profiles

## Pages & Routes

1. **Index (/)** - Main dashboard/home page
2. **HistoryV2 (/history-v2)** - Video history and detection viewer
3. **Moments (/moments)** - Saved moments/highlights
4. **Auth (/auth)** - Authentication page
5. **NotFound (*)** - 404 page

## Key Components

### Navigation Component
- Logo and app title
- Tab navigation (Home, History, Moments)
- Layout selector (history-v1, history-v2)
- User dropdown menu (shows email, logout)
- Login button for unauthenticated users

### FilterSidebar Component
**Order: Group Filter → Camera Selection → Other Filters**

1. **Group Filter** (at top)
   - Groups A-Z (26 groups)
   - Camera distribution:
     - Groups A-L: 4 cameras each
     - Groups M-Z: 3 cameras each
   - Total: 90 cameras (1-90)

2. **Camera Selection** (second)
   - Searchable list of 90 cameras
   - Shows assigned group for each camera
   - Multi-select functionality

3. **Species Filter**
4. **Bracelet ID Filter**
5. **Date Range Filter**
6. **Confidence Level Filter**
7. **Saved Filters** - Save/load filter presets

### Camera-to-Group Mapping

Groups A-L: 4 cameras each (Cameras 1-48) Groups M-Z: 3 cameras each (Cameras 49-90)


### Other Components
- VideoGrid - Grid display of videos
- VideoCard - Individual video preview cards
- VideoPlayer - Video playback with controls
- StreamTimeline - Timeline visualization
- ManualDetectionDialog - Manual detection entry
- FilterBar - Quick filter controls

## Features

### Filtering System
- Species selection
- Camera selection (1-90) with group assignment (A-Z)
- Bracelet ID tracking
- Date range selection
- Confidence threshold
- Save/load filter presets per user

### Authentication
- Email/password authentication
- Auto-confirm enabled for development
- Profile auto-creation on signup
- Protected routes for user-specific data

### Video Management
- Video playback with detection markers
- Timeline with detection highlights
- Manual detection entry
- Viewed segment tracking

## Design System
- HSL color tokens in index.css
- Semantic tokens for all colors
- Dark mode support
- Detection-specific colors
- Timeline-specific colors
- Responsive design throughout

## Asset Files Needed
- src/assets/bird-bluejay.jpg
- src/assets/bird-cardinal.jpg
- src/assets/bird-robin.jpg

## Implementation Notes
1. Enable auto-confirm email signups in Supabase auth
2. All colors use HSL semantic tokens from design system
3. RLS policies properly configured for all tables
4. Supabase client configured with auth persistence
5. Toast notifications for user feedback
6. Mobile-responsive design

## Key Configurations
- Vite server on port 8080
- Path alias: @ → src/
- React Query for data fetching
- Sonner for toast notifications


---

# 🐦 Bird Watching Platform — History / Archive Module

*(Feature, Function & User Journey Overview for UX & DevOps Teams)*

---

## 🔹 Core Features

### **Filtering & Search**

* **Date & Time filters**

  * *Absolute:* From Date + To Date (calendar pickers).
  * *Relative:* Today, Yesterday, Last 24h, Last 7 Days, Last 30 Days, Custom range.
  * *Time-of-day slider:* 00:00 → 23:59 (optional presets: Morning, Afternoon, Evening).
* **Species filter:** multi-select dropdown with search.
* **Camera filter:** select one or multiple cameras.
* **Geolocation filter:** dropdown or map-based picker.
* **Cage state toggle:** IN / OUT / All.
* **Detection type toggles:** Motion / Sound / Anomaly.
* **Free-text search:** notes, uploader, tags.
* **Activity heatmap:** day/hour visualization showing detection density; clickable cells auto-fill filters.

---

### **Results & Browsing**

* **Grid view** (default) with toggle to list view.
* Each card shows:

  * Video thumbnail/preview.
  * Title, uploader.
  * Camera, location, date/time, duration.
  * Tags: species, IN/OUT transitions, anomalies.
  * Quick actions: Play / Add to Playlist / Export Clip.
* Pagination or infinite scroll for large archives.
* Quick load thumbnails for faster browsing.

---

### **Video Player**

* **Embedded player panel** (side or overlay view).
* **Timeline visualization:**

  * X-axis = time.
  * **Markers** for species, motion, sound, anomalies, IN/OUT transitions.
  * **Gaps** in recording shown as gray or broken timeline sections.
* **Y-axis layering (stacked rows):**

  * Row 1 – Species detections.
  * Row 2 – IN/OUT transitions.
  * Row 3 – Motion/Sound events.
* **Hover tooltips:** show timestamp, species, confidence, event type.
* **Playback controls:** play/pause, playback speed (0.25–4×), next/previous detection.
* **Clip actions:** Export with metadata, Add tag/note, Add to playlist.
* **Instant Replay button:** jump back 2 minutes while keeping live focus (optional).

---

### **Metadata & Data Handling**

* Metadata shown: uploader, camera ID, location, date/time, duration, species detected, cage state.
* Export video clip + associated metadata as JSON or CSV.
* Display AI confidence score per detection.
* Show total number of detections per video.
* Store tag/annotation history per user.

---

## 🔹 System / UI Structure

* **Top Navigation Bar:** Logo | Tabs (Live, History, Playlists, Sets, Review) | Profile.
* **Filter Bar:** always visible, full-width horizontal section.
* **Main Layout:**

  * Left = Results grid.
  * Right = Video player panel with detailed timeline.
* **Responsive layout:**

  * On mobile/tablet, filters collapse into dropdown.
  * Player opens as overlay above grid.

---

## 🔹 User Journeys

### **1. Find & Watch**

1. User opens *History* tab.
2. Applies date/species/location filters.
3. System instantly updates results grid.
4. User clicks a video card → opens in player panel.
5. User views timeline, jumps to events, watches interesting segments.

### **2. Analyze & Export**

1. User filters by *species* + *time range*.
2. Opens a video → examines detections on Y-axis timeline.
3. Exports a 30-second clip of a specific detection with metadata.

### **3. Tag & Annotate**

1. During playback, user adds a note or tag.
2. Tags visible in metadata panel; synced to timecode.
3. Other users can filter clips by shared tags later.

### **4. Curate & Share**

1. After finding interesting clips, user adds them to a *Playlist*.
2. Playlists can be shared or exported.

---

## 🔹 Optional Enhancements

* **Heatmap or activity chart** for quick visual scanning of busy periods.
* **Keyboard shortcuts:** ←/→ for next/previous detection, Space for play/pause.
* **AI suggestions:** highlight “interesting” moments (unusual species or behaviors).
* **Bulk export:** select multiple videos to download metadata batch.

---

✅ **Goal:** Enable fast, intuitive exploration of hundreds of hours of bird recordings — filter by time, species, and event; visualize gaps and detections clearly; watch, tag, and export with minimal clicks.



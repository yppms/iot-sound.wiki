## Overview

## Initial Screen

The initial screen must clearly indicate the current connection status:

- Show a visual indicator that confirms:
  - Successful connection to the backend server
  - Successful connection to the controller device
- Display loading or error states if any connection fails
- Optionally provide troubleshooting tips or retry options in case of failure

---

## Played Sound Screen

This screen is responsible for:

- Displaying the currently playing sound, including:
  - File name or sound title
  - Playback progress
  - Option to stop or pause the sound
- Optional: Basic metadata (e.g., source URL, file size)

---

## Sound Collection

This screen allows users to manage and select audio files.

### Features

- **Upload Sound**
  - Users can upload custom audio files from their local device
  - Supported formats should include common types (e.g., MP3, WAV)

- **Sound Database**
  - Show a list of preloaded sounds from the internal database

- **Search from Internet**
  - Provide a search interface to query audio content using an external service (e.g., Google Search API)
  - Allow preview and download of found sounds, if applicable

- **Add to Playlist**
  - Any sound can be added to one or more playlists

---

## Playlist Collection

Playlists are collections of sounds that can be scheduled or played on demand.

### Playlist Types

- **Main Playlist**
  - Plays in a continuous loop
  - Used as the default playback when no other sound is triggered

- **One-Time Playlist**
  - Plays once and does not repeat
  - Ideal for temporary events or announcements

### Features

- Create, edit, and delete playlists
- Reorder items in the playlist

---

## Regular Sound

Regular sounds are scheduled to play automatically at specific times.

### Features

- **List of Regular Sounds**
  - Display a table or list showing each scheduled sound and its play time

- **Add New Regular Sound**
  - Select a sound from the collection
  - Choose specific times and days of the week for playback
  - Optionally enable repeat or one-time playback

---

## Microphone Streaming

This feature allows live microphone input to be streamed through the device.

### Features

- Start and stop microphone streaming
- Display status (e.g., streaming, not streaming)
- Visual indicator for live audio level (optional)

---

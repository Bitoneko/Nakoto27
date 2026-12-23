# Nakoto27

A modern local music player for Android, designed to provide a smooth playback experience, convenient music library management, and a clean, minimal interface.

## Features

- Local music library with tracks, albums, and artists
- Music playback powered by AndroidX Media3
- ExoPlayer-based playback engine
- Background playback through MediaSessionService
- Persistent playback queue and playback state
- Automatic playback position saving and restoration
- Repeat and shuffle playback modes
- Audio focus management
- Playback control through Android media sessions
- Track metadata support, including title, artist, and album

## Tech Stack

- **Language:** Java
- **Platform:** Android
- **Playback Engine:** AndroidX Media3 (ExoPlayer)
- **Media Session:** AndroidX Media3 Session
- **Metadata:** jaudiotagger
- **Development Environment:** Android Studio

## Development

Nakoto27 is the successor to the original Nakoto Music project.

Unlike its predecessor, Nakoto27 is being developed with a more modern architecture, built around AndroidX Media3 and ExoPlayer.

The project focuses on reliable playback, proper background audio handling, persistent playback state, and a more refined user experience.

Development is ongoing, with particular attention to playback architecture, library management, interface design, and overall application stability.

## Requirements

- Android 8.0 or newer
- Access to local audio files

## Playback Architecture

Nakoto27 uses AndroidX Media3 as its core playback infrastructure.

ExoPlayer handles audio playback, while MediaSessionService provides background playback and integration with Android media controls.

Playback state, queue information, and playback position are preserved between sessions, allowing users to continue listening where they left off.

## Project Status

Nakoto27 is actively developed.

The application is under continuous development, and its features, interface, and internal architecture may change as the project evolves.

### © 2026 Bitoneko.
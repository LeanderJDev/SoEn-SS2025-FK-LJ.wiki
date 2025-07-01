```mermaid
---
title: UML Idee
---
classDiagram
    AudioFile ..> Song
    Song ..> Playlist
    Song ..> AudioPlayer
    Playlist ..> UI
    AudioPlayer ..> UI
    class Song{
        +String titel
        +String album
        +String artist
        +AudioFile audioFile <readonly>
    }
    class AudioFile{
        +audioLength
        -audio
        +Load()
        +GetAudio()
        +Dispose()
    }
    class Playlist{
        +String name
        -List<Song> songs
        +GetAllSongs()
        +AddSong(song: Song)
        +RemoveSong(song: Song)
    }
    class AudioPlayer{
        +Song currentSong
        +float playbackSpeed
        +time currentPlaybackTime
        +bool playing <readonly>
        +Play()
        +Pause()
        +Stop()
        +SetPlaybackTime(time: time)
        +SetPlaybackPosition(float: position) <position 0..1>
    }
    class UI{
        handles UI (not implemented in this diagram yet)
    }
    class RecordView{
    }
    RecordView --> PlaybackView
    RecordView --> PlaylistView
    class PlaybackView{
    }
    class PlaylistView{
    }
    class DrawerView{
    }
    class TurntableView{
    }

```
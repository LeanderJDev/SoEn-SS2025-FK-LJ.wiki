```mermaid
---
title: UML Idee
---
classDiagram
    AudioFile ..> Song
    Song ..> Playlist
    AudioFile ..> AudioPlayer
    Playlist ..> UI
    AudioPlayer ..> Turntable
    AudioPlayer ..> UI
    Turntable ..> UI
    class Song{
        +String titel
        +String album
        +String artist
        +AudioFile audioFile
    }
    class AudioFile{
        +uint audioLength
        -AudioStreamMP3 audioMP3
        -AudioStreamWAV audioSamples
        +Load() void
        +GetAudioSamples() AudioStreamWAV
        +Dispose() void
    }
    class Playlist{
        +String name
        -List<Song> songs
        +GetAllSongs() List<Song>
        +AddSong(song: Song) void
        +RemoveSong(song: Song) void
    }
    class AudioPlayer{
        +AudioFile currentAudio
        +float playbackSpeed
        +uint currentPlaybackIndex <readonly>
        +bool playing <readonly>
        -AudioStreamPlayer player <godot>
        +Play() void <this starts audio output>
        +Pause() void <this pauses audio output>
        +Stop() void <this kills the AudioPlayer>
        +SetPlaybackIndex(uint: index) void
        +SetPlaybackPosition(float: position) void <position 0..1>
    }
    class Turntable {
        -AudioPlayer audioPlayer
        -short currentLoop <max 670>
        -float radiansPosition <gets smaller the lower the loop gets>
        -float RPM = 33.3 <this could be adjusted for future features>
        -calculateSongPosition(currentLoop, radiansPosition) : float <0..1>
        +setLoopPosition(float position <0..1>) : void
        +StartMotor()  void
        +StopMotor() void
        +Rotate(float radians) void
        -MoveArm(short Loop) void
        -LiftArm() void
        -LowerArm() void
        +EngageArm() void
        +ReturnArm() void
    }
    class UI{
        handles UI (not implemented in this diagram yet)
        <the following classes will be the UI>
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
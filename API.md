## Audio Player
### Introduction
This Singleton plays SFX and music, but it also can do some extra things   
e.g. We can play song splitted into parts and select to play or not intro and ending of the song or   
set loop for the middle part
### How it works
#### `play_song` function
When you call `play_song` function, in it's first parameter, you define song name.
It looks like `AudioPlayer.Songs.Hill` - it's an enumerator. Then by enumerator Singleton looks up   
for directory, where song data is placed, and loads `init.gd` script, wich have to be inside song directory.   
For more refer to (blah blah blah xd, i'll fill that out later)
#### `init.gd` file
After loading that file, singleton takes it's variables and takes them to the `play_song` or `play_full_song` functions.
Full file should look just like that, noting more is not needed.
```gdscript
extends Node

var song_intros = ["res://content/audio/hill/hill_intro1.mp3", "res://content/audio/hill/hill_intro2.mp3"]
var song_endings = ["res://content/audio/hill/hill_ending.mp3"]
var song_middle = "res://content/audio/hill/hill_middle.mp3"
var song_full = "res://content/audio/hill/hill.mp3"
```

Now let's describe it's variables   
**All of those variables are required. If You don't need them, leave them blank, like `""`, or `[""]`**   
`song_intros` - contains an array of paths to files to be used as intro for song, when more of one is specified, `AudioPlayer` will pick random one   
`song_endings` - contains an array of paths to files to be used as endings for song, when more of one is specified, `AudioPlayer` will pick random one   
`song_middle` - contains path to fhe file with the middle part of the song   
`song_full` - contains path to the file with full song   

(TBC)
#### Playing song
#### Stopping song
### Examples
### Functions
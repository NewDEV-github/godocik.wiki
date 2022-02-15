## Audio Player
### Introduction
This Singleton plays SFX and music, but it also can do some extra things   
e.g. We can play song splitted into parts and select to play or not intro and ending of the song or   
set loop for the middle part
### How it works
#### `play_song` and other similar `play_` functions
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
var song_middle = ["res://content/audio/hill/hill_middle.mp3"]
var song_full = ["res://content/audio/hill/hill.mp3"]
```

Now let's describe it's variables   
**All of those variables are required. If You don't need them, leave them blank, like `""`, or `[""]`**   
`song_intros` - contains an array of paths to files to be used as intro for song, when more of one is specified, `AudioPlayer` will pick random one   
`song_endings` - contains an array of paths to files to be used as endings for song, when more of one is specified, `AudioPlayer` will pick random one   
`song_middle` - contains an array of paths to files to be used as the middle part of the song, when more of one is specified, `AudioPlayer` will pick random one   
`song_full` - contains an array of paths to files to be used as full song, when more of one is specified, `AudioPlayer` will pick random one   

***

For SPX Effects, file looks a bit differrent:
```gdscript
extends Node

var sfx_file = ["res://content/audio/sfx_test/niemamnietu.lol"]
```
It also has one specific variable
`sfx_file` - contains an array of paths to files to be used as the sound effect, when more of one is specified, `AudioPlayer` will pick random one   


#### Playing song
When `AudioPlayer` is called to play song, it gets song index from enumerator   
With sound index and special dictionary containing song names for each index, like:
```gdscript
var _song_indexes = {
	"0": "hill"
}
```
It just takes song name by index You gave at 1st argument of each `play_song` or `play_sfx` function   
With song name it is searching inside `res://contents/audio/<song_name>/` for the `init.gd` file wich was described previously.   
Before playing singleton copys data from variables in `init.gd` file and parses them into Dictionary   
With data of song You want to play in that dictionary now it can play song.   

* Playing song from parts

After searching for data it takes paths to files You entered in `init.gd` file, randomize them from arrays, and after randomizing   
it just loads them as stream data for specific `AudioStreamPlayer` nodes inside the singleton, and play the music.   

Meanwhile it also creates an temporary queue, so when e.g. middle part is finished, it checks that the ending part is also in the queue, plays that part if so and removes middle part from queue

When ending was played, the queue is cleared

* Playing song from file

After searching for data it takes paths to files You entered in `init.gd` file, randomize them from array, and after randomizing   
it just loads randomized file as stream data for specific `AudioStreamPlayer` node inside the singleton, and play the music.
Just like above ;3
   
#### Stopping song
It just stops ALL `AudioStreamPLayer` nodes in the singleton, nothing more to say ;3

### Examples
#### Playing a full song
```gdscript
extends Node
func _ready():
	AudioPlayer.play_full_song(AudioPlayer.Songs.Hill)
```
#### Playing a song partially
```gdscript
extends Node
func _ready():
	AudioPlayer.play_song(AudioPlayer.Songs.Hill)
```
### Functions
In this chapter, we will look at some common scenarios that go beyond those discussed in the [Getting Started](https://github.com/florian1345/rambot/wiki/Getting-Started) guide.
This is not (necessarily) intended to be read from top to bottom, but you can read whichever section you are interested in.

# Multiple layers

To play audio on multiple layers simultaneously, create two differently named layers with `!layer add <name>`, such as `!layer add music` and `!layer add ambience`.
Now, with the bot connected in a voice channel, execute two `!play` commands, one on each layer, for example `!play music X` and `!play ambience Y`.
Rambot will simply add the audio from both layers and play that in its voice channel.
To obtain a list of all created layers, run `!layer list`.
To remove old layers you no longer need, run `!layer remove <name>`.

# Controlling the volume

Volume is realized as a so-called "effect".
These are wrappers around audio sources, such as music files, which modify the underlying audio in some way.
In the case of the volume-effect, this is simply reducing or raising the volume.

Effects are added to individual layers using the `!effect add` command.
This allows you to assign different volumes and other effects to different layers.
In the case of volume, run `!effect add <layer> volume=<volume>`, where `<layer>` is the name of the layer whose volume you want to control and `<volume>` is a number that controls the volume, where 0 is off and 1 is full volume.
For example, if you want to play audio on the `music` layer at half volume, run `!effect add music volume=0.5`.

If you want to change the volume later, you can run the same command again with different volume value.
The old volume effect is automatically removed.
To reset the volume to original (equivalent to 1), you can run `!effect clear <layer> volume`, which removes all `volume` effects from the layer `<layer>`.

# Playlists

Playlists behave equally to ordinary audio, but allow playback of multiple pieces in a row.
It is not possible to nest playlists.
Rambot's default plugins support two kinds of playlists: folders and JSON files.

## Folder playlists

Run `!play <layer> <folder>` where `<folder>` is a directory relative to the root directory you configured in the configuration file.
The bot will play all files in that directory.

## JSON files

Run `!play <layer> <json>` where `<json>` is the path of a file with the `.json` extension relative to the root directory you configured in the configuration file.
The file must contain a single JSON array of strings which are interpreted as audio descriptors, as if they were used in a `!play` command.
An example JSON playlist file may look as follows.

```
[
  "memes/megalovania.ogg",
  "actual_music/moonlight_sonata.mp3"
]
```

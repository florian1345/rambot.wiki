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

# Looping

Rambot supports looping of individual pieces or playlists.
This is realized by a concept similar to effects introduced in [Controlling the volume](https://github.com/florian1345/rambot/wiki/Advanced-Usage#controlling-the-volume): Adapters.
An adapter is to a list of descriptors what an effect is to an audio stream.
They have the ability to reorder, extend, shorten, or generally modify playlists in any way.

One adapter is called `loop`.
It can be added to a layer by the command `!adapter add <layer> loop`.
From now on, every `!play` command executed on that layer will be looped indefinitely.
To revert that setting, run `!adapter clear <layer> loop` to remove all `loop` adapters from that layer.

Contrary to effects, adapters are applied only when a new audio is played.

# Shuffling

Shuffling of playlists is realized as an adapter provided by a default plugin.
Adapters were introduced in [Looping](https://github.com/florian1345/rambot/wiki/Advanced-Usage#looping).
Add the `shuffle` adapter to a layer by executing the command `!adapter add <layer> shuffle`.
From now on, any playlist you play on the layer will be randomly shuffled.
Run `!adapter clear <layer> shuffle` to revert this change.

## Caveat: Shuffle and Loop

When multiple adapters are applied to a layer, the first added adapter is applied first, then the second one.
This has consequences for the interaction between `loop` and `shuffle`.

If you add `shuffle` first and then `loop`, the playlist will first be shuffled and then that same shuffled playlist will be repeated forever.
That is, every iteration will have the same shuffling.
Contrary, if `loop` is added before `shuffle`, the latter adapter will shuffle only segments until the first repeat, after which the next segment is shuffled.
This means that each iteration of the playlist will have a new, random shuffling.

To check the order of adapters, run `!adapter list <layer>`.
The adapters at the top of the list are applied first.

# Play files from the internet

By default, file plugins can play files that are hosted on the internet for direct download.
Simply pass the URL of the file to a `!play` command.

If you want to prevent this functionality for security reasons, you can set the `allow_web_access` entry in the configuration file to `false`.

# Server-specific root directories

If you use the bot on different Discord servers, you may want to specify different root directories.
To do this, run the command `!directory <root>` where `<root>` is the path of the root directory you want to set on the server where you write this command.
If you omit the `<root>` parameter, the root directory will be set to the global one specified in the config file.

You must be a bot owner as introduced in [Getting Started](https://github.com/florian1345/rambot/wiki/Getting-Started) in order to execute the `!directory` command.

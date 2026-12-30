# Civilization V Mac fix: crossplay with Windows, and 2 bundled crash fixes

This is a small script for the Steam version of Civilization V on macOS. It does two separate things:

- **Lets a Mac play multiplayer with Windows players.** This stopped working in 2019, when the Mac
  version became 64-bit.
- **Fixes two crashes** that only happen on Mac. One happens when a civilization regains its
  original capital. The other can happen when a city-state is liberated.

The script doesn't change any gameplay. The fixes for the crashes add two checks in the game's compiled code that should always have been there, and enabling crossplay with Windows machines takes one line of text. The script is set up so it's very easy to undo the changes, and running 'Verify integrity of game files' in Steam will always reset your files to their initial state. It doesn't download anything, and I've done my best to make it simple and easy to validate that it's not malicious.

There's a (pretty long) write-up of the capital crash and the fix on my site here: <https://arthurthiele.com/writing/civ-v-capital-crash/>

There's also a shorter write-up of the crossplay fix here: <https://arthurthiele.com/writing/civ-v-crossplay/>

And one of the city-state crash here: <https://arthurthiele.com/writing/civ-v-city-state-crash/>

This should work for any Mac running macOS Catalina (2019) or later. Doesn't matter whether it's Intel or Apple Silicon.

---

## How to use this

**1.** Download [`civ5-mac-fix.sh`](civ5-mac-fix.sh): click the link, then the download button in the top right. It will land in your Downloads folder.

**2.** Quit Civilization V if it is running.

**3.** Open **Terminal** (press `Cmd`+`Space`, type `Terminal`, press Enter), then copy this line,
paste it into the Terminal window, and press Enter:

```
bash ~/Downloads/civ5-mac-fix.sh
```

You should see this, followed by short notes on what to expect in multiplayer and how to switch it back:

```
Found Civilization V. Original backed up alongside it.
Fixed: capital recapture crash.
Fixed: city-state stance crash.
File re-signed so macOS will load it.

Multiplayer: set to play with Windows.
```

Start the game. Both crashes are fixed, and you can host or join multiplayer games with
Windows players.

**Expect one hiccup at the start of every new game with Windows.** Near the end of the first turn, the
game pauses briefly and the joining player's map changes, sometimes completely. Nothing is broken, and you
can keep playing. It's also easy to avoid: see [Playing with Windows](#playing-with-windows).

One thing changes that you should know about: while set up this way, your Mac **can't join Macs that
haven't run this script**. See [Playing with unmodified Macs](#playing-with-unmodified-macs) below.

To check your game's status, this command reports what state your game is in and changes nothing:

```
bash ~/Downloads/civ5-mac-fix.sh --check
```

**If it can't find your game** (a Steam library on an external drive, say), point it at the app:

```
bash ~/Downloads/civ5-mac-fix.sh --path "/path/to/Civilization V.app"
```

## Playing with Windows

Nothing more to do. The Windows player does not need to install or change anything. You can host or join a
multiplayer game as usual.

**Windows and Mac game versions generate maps differently, I couldn't figure out how to solve this.** The Mac and
Windows versions generate different maps from the same settings, sometimes making the map look completely different. At the end of turn 1, the game notices, there's a resync, and all players reset to the host's map. After that, all players' maps will stay in sync as normal.

**This can be annoying, because it means non-host players will take turn 1 on a map that's not the 'real' map, making settles, moves etc based on incorrect information.**

You can just cope with this, it's basically fine (doesn't bother me that much, I just settle in place and skip). It's a small disadvantage to non-hosts.

To skip that entirely: 
- **the host saves on the very first turn before anyone moves,** 
- **everyone leaves,**
- **the host reloads the game from that save and everyone rejoins**. 

The newly loaded game gives everyone the host's map from the start.

## Playing with unmodified Macs

The game only lets players connect when they report the same version, and a Mac can report either
the Mac one or the Windows one, not both. So a Mac set up to play with Windows can also play with
other Macs that have run this script, but not with Macs that haven't.

To play with unmodified Macs, keeping the crash fixes:

```
bash ~/Downloads/civ5-mac-fix.sh --play-with macs
```

And to go back to playing with Windows:

```
bash ~/Downloads/civ5-mac-fix.sh --play-with windows
```

You can switch this whenever you want, and it won't disable the fixes for the crashes.

### What I've tested so far

- A 125-turn game over the internet through Steam, between a Mac and a Windows PC, lasting about
  three and a half hours.
- A 146-turn game between a Mac and a Windows PC on a local network, with AI civilizations and
  city-states, with no problems after the first-turn correction.
- Hosting from both the Mac and the Windows machines, up to about 5 turns into the games, on a local
  network.
- A 122-turn game between two Macs that were both set to play with Windows, on a local network.
- A Mac with the capital fix playing an unmodified Mac, using `--play-with macs`.

Games with mods are untested. If you try one, I would like to hear how it goes.

## Undoing it

```
bash ~/Downloads/civ5-mac-fix.sh --undo
```

That removes the crash fixes and sets multiplayer back to how the game shipped. Steam's **Verify integrity of game files**
also restores everything, and any game update will undo it as well. Run the script again afterwards.

## Doing it by hand

If you would rather not run someone else's script, which is reasonable, you can do it yourself. This will have exactly equivalent results to running the script. 
The "before" and "after" bytes are in the write-ups of the
[capital crash](https://arthurthiele.com/writing/civ-v-capital-crash/) and the
[city-state crash](https://arthurthiele.com/writing/civ-v-city-state-crash/).

1. Back up `Civilization V.app/Contents/MacOS/libCvGameCoreDLL_Expansion2_DLL.dylib`, then open it
   in a hex editor.
2. Search for each "before" byte sequence. Each has exactly one match. If you find none, or more than
   one, stop: you have a build this has not been tested on.
3. Replace each with its "after" sequence, save, and run
   `codesign --force --sign - "<path to that file>"` in Terminal.
4. To play with Windows, edit the line in `App.json` shown in the
   [crossplay write-up](https://arthurthiele.com/writing/civ-v-crossplay/) with a text editor.

## Checking it for yourself

- The script is short and written to be read. You are encouraged to read it before you run it.
- It finds each place to patch by its exact bytes and **refuses to write anything unless it finds
  exactly one match**, so it can't mangle a version it doesn't recognise.
- It backs up the original library first, and running the script with `--undo` puts things back as they were.
- It never touches the game's main program, only the rules library and one text file.
- Firaxis released the rules-engine source publicly, and `objdump` will show you the same functions on
  your own machine.

**Don't install a patched game file from a stranger**, including from me. That is why this is a
script that edits your own copy, and not a replacement file.

## Overview

SquareDesk is a "Square Dance Caller's Helper", containing a fully-featured music player, HTML cuesheet editor, and a sequence designer ("checker mover"). SquareDesk contains a powerful MP3 player with independent pitch and speed controls, a powerful search facility, a 3-band equalizer, and a powerful automatic timer capability. It also provides a built-in copy of “sd”, one of the best square dance sequence designers available, adding a graphical view of the square. The Reference tab provides access to TXT, PDF, and HTML files, and you can even run a local copy of Taminations here, if you want to. SquareDesk is native, so it's fast and responsive. SquareDesk is also free (as in beer).

The source code is now available as Open Source on GitHub, under GPL2/GPL3 licenses, so that others can develop new features as well.

**No fees, no payments, ever. Feel free to install and use it! All I ask is that you let me know about any bugs you find, or any suggestions you have for making it better.**


SquareDesk looks like this (Light Mode):

![LightModeMusicTab](https://github.com/user-attachments/assets/23e0c20c-1619-4ba9-9b24-13f5aa9bf4e6)

And in Dark Mode:

![image](https://raw.githubusercontent.com/mpogue2/SquareDesk/master/SquareDesk-DEV/test123/docs/graphics/DarkMusicTab.png)

## Prerequisites

### Mac OS (Apple Silicon)
- Apple Silicon Mac system (SquareDesk has been tested on Sequoia on M4 MacBook Air, and it should work on all M1/M2/M3/M4 systems) + Mac OS X 15.4 (or later)

### Mac OS (Intel X86 Silicon) is no longer supported -- contact me if you are interested in supporting it!

### Linux (no longer supported -- contact me if you are interested in supporting it!)

### Windows (no longer supported -- contact me if you are interested in supporting it!)


## Downloading SquareDesk (Mac OS X)

Prereleases of SquareDesk for Apple Silicon (M1/M2/M3/M4) are now available on Google Drive.
SquareDesk is in active development, and new prereleases are posted as they become available.  
Installation instructions can be found in that same Google Drive folder.

Anybody with this link should be able to download the latest SquareDesk prerelease:

[> https://drive.google.com/drive/folders/1gLM7LrDGktfrjJj3spl9iX6tdGNQxzXF?usp=sharing
](https://drive.google.com/drive/folders/1SWRqs1nQf0l_gm3AZPYjDyK8DdEIB13b?usp=sharing)

> **Be sure to back up your Music Directory before trying any new release, just for safety!**

## Installing SquareDesk (Mac OS X)

1. If you have an Apple Silicon M1/M2/M3/M4 Mac, make sure you are running Mac OS X 15.4 (Sequoia) or later. Earlier versions of Mac OS might work, but may have problems.  If you do choose to install on an earlier version of MacOS, please let me know what you find!

2. Install SquareDesk by first double-clicking on the `SquareDesk_<version>.dmg` file. Then, drag the SquareDesk icon to the Applications icon.  This makes a copy of SquareDesk in your Applications folder.

3. If you ever need to uninstall, just drag SquareDesk from your Applications folder to the Trash.

4. NOTE: Multiple different versions of SquareDesk are OK on a single system, as long as you only run one of them at a time.

## Start using SquareDesk

### Optional Startup Wizard

There is an optional “Startup Wizard” (File > Startup Wizard) to help you create the main Music Directory and subdirectories, and to copy some initial MP3 files into it. Select File > Startup Wizard... to get step-by-step help with the initial setup. You generally won't need to do this more than once.

Note that the Startup Wizard won't actually do anything until you click on “Done” on the last page of the wizard.

### Manual Startup

1. When you first start up SquareDesk, it will create a "Music Directory" for you, called "/Users/&lt;your user name&gt;/SquareDeskMusic".  Everything that SquareDesk needs is contained in this directory.  You can change which folder is used for SquareDesk at any time (see Preferences).

**Note this when using a cloud drive folder as root directory:**
SquareDesk needs the entire file tree for the Music Directory physically present on your laptop, or else weird things can happen. Some services like iCould are automatically optimizing your disc space wich means that some files that are more rarely used than others will be physically deleted from your disc and reloaded on demand. Reloading only works when your computer has access to the internet. Note that that might clause problems or longer load times. Problems you want to avoid when using Square Desk at stage time. Therefore it advisory to use a 'Keep this folder loaded' option, if available.

When using iCloud is to do this:

* go to your iCloud Drive folder in Finder, and locate your Music Directory
* Right-click on your Music Directory, and make sure that "Keep Downloaded" is checked
* wait until everything that was previously migrated to the cloud to save space is downloaded again and is present on your local storage device (this can take a long time)
* you can check completion by making sure that the down-arrow-in-black-circle is present on your Music Directory in Finder

**Should look like something like this:**
[![alt](url)](https://private-user-images.githubusercontent.com/6316003/522800729-61203ecc-4d06-4bc5-8a76-712fc93be7a0.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU0OTQwOTUsIm5iZiI6MTc2NTQ5Mzc5NSwicGF0aCI6Ii82MzE2MDAzLzUyMjgwMDcyOS02MTIwM2VjYy00ZDA2LTRiYzUtOGE3Ni03MTJmYzkzYmU3YTAucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTIxMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTEyMTFUMjI1NjM1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZGMxYmQ2ZWE4OTNlMTBmN2Q0OWI5NDNkNmMzOTg3NjJiODAyYjEzOTE2MDI0Njg4ZmY5ODRkYzY3Nzk4MGY3NSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.cmFHIrpQo6M9Iw_UfSAt0Q5z2hyeQEsEVZc6GuEqNV4)
Image
If this hasn't been done, it will look something like this (if the folder is not present locally, but you can migrate it back to local storage):

Image 
or this (if the folder has already been downloaded to local storage, but it might still migrate back to Cloud-only):

Image

2. Within that Music Directory, create the following subdirectories/folders: patter, singing, vocals, xtras. You can actually use any names you like, but the names “patter”, “singing”, “vocals”, and “xtras” are special, and will be specially colored in the music selection pane. These names and colors can be customized in the Preference dialog.

> Automatic Beat Per Minute (BPM) detection is turned off for songs in the “xtras” folder, and Loop defaults to ON for songs in the “patter” folder. It would also be a good idea to create a subdirectory called “playlists”, to hold the playlist files, which are human-readable CSV files.

3. Put some music files (e.g. MP3, WAV, FLAC) into the subdirectories by copying them there. 

> NOTE: You can use Aliases, if you want, to save disk space, but be sure that the alias names end in “.mp3” and not “alias”

4. Music filenames should look like this: "RR 123 – Lovin' You.mp3", where RR123 is the label and record number, and “Lovin' You” is the name of the song. If you follow this naming convention (and most of the record labels are now using this convention, or something close to it), the music selection pane will let you sort by individual fields, including label, label number, type, and title.

> If your files are the other way around, e.g. Lovin' You - RR 123.mp3, you can change the filename style in the Preferences dialog. If you use a mix of styles, there's also a “take your best guess” option that works for most filenames.

5. **Searching**: Type something into the Search field to search your music titles for matches. Anything containing the string you type will remain in the Song Table pane. Click on the X in the Search box to go back to showing all your music, or press the ESC key.

6. **Sorting**: Clicking on “Type”, “Label”, or “Title” in the header row in the Song Table will sort by that column.

7. Loading music for playback: Double-click on a music file to load it. When loaded, the title of the song (without the Label part) will appear above the time bar. 

> Note that double-clicking will not start playback immediately (unless you want it to. To do this, go to the Music menu and enable the "Autostart Playback" option).

8. You can then play/pause the music, and change tempo and pitch and volume independently. There's also a 3-band Equalizer (EQ) to balance the bass, midrange, and treble of your music. 

9. Hold down the Control key and click on a song (or Right click on a song), then select “Reveal in Finder” to open the folder containing that song.

10. Most functions are also found in the pull-down menus at the top. In addition, there are re-assignable keyboard shortcuts for most common operations (see the Keyboard Shortcuts section below).

## Preferences

1. There are several **Music preferences** settable on the Music tab of the Preferences Dialog.

    **Music Directory**: Click on “Choose...” to pick a new directory where you have music.

    **Music Names**: Choose the naming style that you prefer, either “Label – Title” or “Title – Label” or “Best guess (or a mixture of both formats”. Guesses won't always be correct, but they're right about 99% of the time.

    **Music Types**: You can choose your own names for the subdirectories of the Music Directory that hold your patter, singing calls, etc. If you use more than one name for a particular type, separate the names by semicolons. Each type also has a color, that is used in the searchable song table, and in the Clock Coloring option (see below). Set the color to #FFFFFF to reset it to the default color.
For example, you might want to put Christmas patter records into <Music Directory>/Patter/Christmas. In this case, their Type will be “Christmas”, but they will also be treated as Patter.

    **Toggle Sequence**: When the "T" key is pressed, SquareDesk will toggle between the Music Player tab and the Lyrics tab.  If you would like to change that behavior, add a ";" separated list here.  For example, "Music Player;Lyrics;SD".

    **Behavior**: When you start playing a singing call, checking this box will tell SquareDesk to automatically take you to the Lyrics tab (if lyrics are available).

2. On the **Hotkeys** tab of the Preferences Dialog, you can change which keys are used to access each SquareDesk function. To assign a new hotkey, click on an existing entry in the Hotkey column, and then press the new hotkey on your keyboard.  Click on the X to clear out a hotkey entry.

3. The **Sessions** tab in Preferences allows you to customize the Sessions menu. SquareDesk can keep a separate track of how long ago you played each song in the new “Age” column, and a separate list of taught calls, for each session. Sessions can be automatically chosen on startup, by day, and by time of day, or you can choose “Default to first session” to have session selection manual (or ignore it altogether)..

    **Name** is an arbitrary name for your session. Names must be unique.

    If you have set the pulldown on the bottom right to Set session on startup to specific day and time, on startup the session will be set to the last time From on the current Day. If you call for a single club on any given day, just replace the day names with the name of the appropriate club. If you call for multiple clubs on the same day, set the start time to before when you’d start SquareDesk for each dance. When you start SquareDesk, it will look for the latest session on a given day that’s before the time you start Square Desk.

    If no session starts before the current time on the current day (eg: it’s 5PM on Tuesday, but your only Tuesday entry starts at 6:30), the session will be set to the first session in the list.

    If you have set the pull-down on the bottom right to Default to first session, then every time you start Square Desk it will just choose the top entry, and you’ll have to manually select your session.

4. The **Tags** tab in Preferences allows you to define colored tags that can be set on each individual song.  You can then search for "all songs with the tag Halloween" by typing "#Halloween" in the Title search field.

5. The **Experimental** tab in Preferences allows you to try out several experimental features.

    **Enable Clock Coloring by Song Type**: If enabled, playback will create parts of a color-coded ring around the outside of the analog clock. Each minute within the hour is color-coded by the song type that was played last in that minute. This allows you to see how long your patter and singing calls ran during the last hour. The colors are the same as chosen in the Music tab of the Preferences dialog.

    **Break timer**: SquareDesk keeps track of how long you haven't been playing music. When you are in break, a break timer will appear above the analog clock (e.g. “BK=6:30”). If you haven't been playing anything for more than N minutes (you choose N), a red message will appear “BREAK OVER”.

    SquareDesk now uses a “zero touch” method for determining when the break starts and ends. This method doesn't require remembering to click a button to start the break. Whenever your singing call ends (or any other non-patter song ends), the break will automatically start. If you pause your patter for more than 30 seconds, the break will also automatically start (minus the 30 seconds that have already elapsed). You can restart the break timer by clicking once on the “BK=mm:ss” text.

    **Patter Timer**: SquareDesk keeps track of how long you have been playing Patter. If your patter has gone on for more than M minutes (you choose M), a red message will appear (“LONG TIP”), to remind you to move on to the singing call, or to give the dancers a break.

    SquareDesk now uses a “zero touch” method for determining when the patter section of the tip starts and ends. This method doesn't require remembering to click a button to start the patter timer. Whenever you play patter, the patter timer will start. If you pause your patter for less than 30 seconds, you'll stay in Patter mode. You can restart the patter timer by clicking once on the “PT=mm:ss” text, or by pressing the PERIOD key, or by clicking on the STOP button.

    **30 second warning**: When checked, will play the <MusicDirectory>/soundfx/thirty_second_warning.mp3” file (without stopping the music). The default sound is a verbal warning, but you can overwrite this file with any sound you prefer.

    **Set song's initial BPM**: When checked, SquareDesk will always try to set the tempo (beats per minute) to your selected value, when a song is loaded. If it can't do so, it will set the tempo to 100%, and you can adjust it manually from there. This only works once for new songs – after that, SquareDesk will remember the new tempo as your preference for this song.

    **Show time remaining**: Select this option, if you prefer to see Time Remaining in the song, rather than the current time within the song.

    **Turn on Airplane Mode**: This setting is no longer used.

    **Animation dropdown menu**: Controls how fast the dancers move from call to call on the SD page.  Note that dancers do NOT move on a normal dance path, they just move directly from start position to end position.  (This is different from the way Taminations works.)

    **Automatic enter to force "subsidiary call**:  Controls how Subsidiary calls work in SD.

    **Allow in/out and loop editing only when lyrics editing is unlocked**: Check this box, if you want to prevent accidental changes to in/out loop points.

    **Swap Input and Available Calls sides**: Controls the visual layout of panes in SD.

## Global FX

1. **Boost Intelligibility**: adds a gentle suppression of frequencies used by the human voice, to make your calling stand out more.
2. **Pan/EQ Volume Compensation**: raises or lowers volume overall, to compensate for volume changes from other pieces of equipment (e.g. an external mixer). Turning it up too high will likely cause clipping distortion.

## Music Tab (Dark Mode)

![DarkMusicTab3](https://raw.githubusercontent.com/mpogue2/SquareDesk/master/SquareDesk-DEV/test123/docs/graphics/darkMusicTab_with_bubbles.png)

1. **Song Title**: name of the currently-loaded song 
2. **Time-in-song/Length**: where the playback head is right now, and the total length of the song (minutes:seconds)
3. **STOP button**: stops playback, and rewinds the play position to the beginning. Pressing the ESC key twice will first clear the search field, and then will stop playback.
4. **PLAY/PAUSE button**: if the player is currently NOT playing, pressing this button will begin playback. If the player is already playing, pressing this button will pause playback at the current position.
5. **Waveform Display**: you can click and drag the green playback head marker at any time to move the play position to a new spot. Clicking on the Waveform Display to the right or left of the current play position will move the play position to that spot.  Blue brackets ('[' and ']') indicate the loop points.  If Normalization is turned on (Music > Normalize Track Audio), the waveform display will reflect the new normalized audio, with peaks scaled to the 1.0 mark.  Waveform colors reflect different "musical sections" in the song, making it easier to set loop points at the beginning or end of those sections.
6. **Loop Start**: Click on this button to set the Loop Start position to the current playback head position.  This can be optionally quantized to the beat, or to the first beat of a measure.  The MM:ss.sss shows the current loop start point in minutes:seconds.  This can be adjusted to the microsecond.
7. **Loop End**: Click on this button to set the Loop End position to the current playback head position.  This can be optionally quantized to the beat, or to the first beat of a measure.  The MM:ss.sss shows the current loop start point in minutes:seconds.  This can be adjusted to the microsecond.
8. **Test Loop**: Starts playback about 5 seconds before the Loop End position, allowing you to hear how "seamless" the loop transition is.
9. **Pitch slider**: changes the pitch, without changing the tempo. This setting is remembered on a per-song basis.
10. **Tempo slider**: changes the tempo, without changing the pitch. This setting is remembered on a per-song basis.
11. **VU Meter**: dynamically shows the current L and R levels (or LR in Force Mono mode).  (Green = OK, Yellow = Caution, Red = High)
12. **Volume slider**: changes the volume of the song. Note that the main system volume control will affect the volume of all songs. This setting is remembered on a per-song basis.
13. **Three-band EQ sliders (B/M/T)**: changes the Bass, Midrange, and Treble. These settings are remembered on a per-song basis.
14. **Clock**: current time.  There is also a "clock coloring" mode which (if turned on in Preferences) will show the type of what was played for each minute.  This can be used to easily see when tips began and ended, and break time.
15. **Multi-search field**: typing anything in this field will narrow the search in the Song Table. Press ESC once or click on the X to clear this field.  Press Cmd-F to move the cursor to this field.  You can also use colons to separate Type:Label:Title fields (for example, "sing:RIV:Ready" would find all the songs that are singing calls, from Riverboat, where the title contains 'ready').
16. **Track filters**: Double-click to move a filter to the next empty palette slot.  Displays tracks from individual music directory folders. Right-click context menus are available to load a Track Filter to a palette slot.
17: **Playlists**: Double-click to load a playlist to the next empty palette slot. Right-click context menus are available to load a Playlist to a palette slot.
18. **Palette slots**: Each palette slot can hold either a Track Filter or a Playlist.  Double-clicking on an item in a slot will load it. Right-click context menus are available to move items up/down/etc.
19. **Song table**: shows all of the music in your Music Directory. Click on a column heading to sort that column. Right-click on a song to get a song-specific context menu (e.g. add to playlist, reveal in Finder, etc.).
20. **Load Status**: various status messages, or error messages
21. **SD and Audio Status**: SD status shows current dance level for the SD checker mover tab, as well as the current SD Dance name (sequences developed in SD are groups into Dances).  Audio status shows the current audio output device.  Changing the Audio Output device in the Sound control panel OR plugging in a 3.5mm device into the headphone jack will be automatically picked up by SquareDesk.
22. **Audition song**: Press and hold to listen to a song without loading it.

## Cuesheet Tab (Dark Mode)

![CuesheetTab](https://github.com/mpogue2/SquareDesk/assets/6316003/4892e24e-173a-41e4-a468-c232fc552851)

The Cuesheet tab provides a separate tab for Lyrics (or Patter) text associated with a song.  The lyrics must either be a .htm, or .html file located in the same directory as the singing call, or in a folder called "lyrics" in your music directory, with a filename that is similar to the MP3's filename (e.g. “ABC 123 - Rocky Top.htm” or “ABC 123 - Rocky Top.html” would be the cuesheets that go with “ABC 123 - Rocky Top.mp3”)

While in the Cuesheet tab, you can scroll up and down with the mouse wheel, or using Page Up/Down keys.

1. **Song Position**: Click on the Song Position slider to jump within a song.  The blue '[' and ']' indicate where the loop points are.
2. **Time in track**: Tells you where the playback head is in the track.
3. **Loop controls**: These controls work the same as their counterparts on the Music tag.  Use Start Loop/End Loop to set loop points, and their exact times are shown in the MM:SS.sss boxes.  
4. **Style buttons**: When the cuesheet is unlocked for editing, you can highlight some cuesheet text, and then click one of these buttons to change the text style.  "B" = bold, "I" = italic.  Highlight text and click the Clear Formatting button to get rid of any existing formatting.
5. **Unlock for editing button**: Click this to make the cuesheet editable.
6. **Simple HTML editor**: This is a simple WYSIWYG (What You See Is What You Get) editor for HTML.  

### Editing cuesheets
When a cuesheet is loaded, you can edit that text by clicking on the UNLOCK FOR EDITING button.  When done, click Save to save your changes, or Save As... to save your changes under a new name.

- When editing text, select the text, then click a button to change the formatting.
- To clear all formatting, select the text, then click Clear Formatting.
- Text can have only one of the following formats:  Title, Label, Artist, Header, Lyrics.
- Any text can also be made bold or italic.

> Note that SquareView uses a separate file called "cuesheet2.css" to indicate what colors are used.
SquareDesk does NOT use that file, and SquareDesk will try hard to clean up your cuesheet by embedding
a CSS file (making each cuesheet self-contained).  SquareDesk will also delete almost all of the junk 
that Microsoft Word adds when converting a Word doc to HTML.  The resulting cuesheet can be opened and 
edited using any text editor.  It can also be emailed to a friend, without having to also include the 
'cuesheet2.css' file.

## SD Tab (Dark Mode)

![SDTab](https://github.com/mpogue2/SquareDesk/assets/6316003/a821f969-9538-49f6-9d8b-6603ac609a94)

- Click 'New' to make a new sequence, and to make it editable. 
- Click 'Unlock' with an existing sequence, to make it editable.  
- Type calls into the text edit box at the bottom of the sequence.
- Click 'Save' to save that sequence.
- When not editing, you can use:
- - Up/Down arrows to move up and down within the sequence
- - Left/Right arrows to move between sequences
- - function keys (F1,F2,F3,F4) to move between sets of sequences (called 'frames')
- - press 'G' to mark a sequence 'good', or 'B' to mark a sequence 'bad'.  In both cases, it automatically moves to the next sequence.
- You can make a new Dance by creating a new folder (in Finder) in &lt;MusicDirectory&gt;/sd/dances .  Each dance is a collection of frames, which in turn is a collection of sequences.
- Deleted sequences are remembered in a file called "deleted.txt".
- A record of which sequences were used is kept in a file called "sequenceUsed.csv".
- Sequences that you design are associated with your userID and authorID, in a file called ".squaredesk/metadata.csv", which can be manually edited to setup your name.  All sequences are given a globally unique identifier, in part based on your userID (which is automatically assigned to you when you start SquareDesk). New sequences are automatically assigned a new globally unique identifier. Edited sequences are given a new globally unique identifier, to distinguish them from the old sequence.  The metadata file is current a hidden file in the Music Directory.  You can see these files by using Finder, and pressing Cmd-Shift-period (press Cmd-Shift-period a second time to hide the normally-hidden files).  

## Reference Tab (Dark Mode)

![ReferenceTab](https://github.com/mpogue2/SquareDesk/assets/6316003/5258de4b-f453-4033-a2c1-dd57716767c1)

A .txt, .pdf, or .htm file placed into <MusicDirectory>/reference will show up here. Each file will show up as a separate tab. If your filename starts with a three digit number starting with “1”, you can control the order that the documents will show up as tabs. For example, “100.Basic Definitions.pdf” (a Callerlab definitions document) would show up as the first tab.

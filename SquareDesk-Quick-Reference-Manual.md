## Overview

SquareDesk is a "Square Dance Caller's Helper", containing a fully-featured music player, lyrics/cuesheet editor, and a sequence designer. SquareDesk contains a powerful MP3 player with independent pitch and speed controls, a quick-search facility, a 3-band equalizer, and a powerful automatic timer capability. It also provides a built-in copy of “sd”, one of the best square dance sequence designers available, adding a graphical view of the square. The Reference tab provides access to TXT, PDF, and HTML files, and you can even run a local copy of Taminations here, if you want to. SquareDesk is native on Mac OS X and Linux, so it's fast and responsive. SquareDesk is also free (as in beer).

The source code is now available as Open Source on GitHub, under GPL2/GPL3 licenses, so that others can develop new features as well.

I'm looking for general comments, specific comments, suggestions, and especially bug reports.  Any feedback you can provide would be helpful!

## Prerequisites

### Mac OS
- Intel X86 Mac system + Mac OS X 11.7 (Big Sur or later), OR
- Apple Silicon M1 Mac system + Mac OS X 13.2 (Ventura or later)

### Linux (coming soon)

### Windows (no longer supported -- contact me if you are interested in supporting it!)

## Installing SquareDesk (Mac OS X)

1. If you have an Intel Mac, make sure you are running Mac OS X 11.7 (Big Sur) or later.  If you have an Apple Silicon M1 Mac, make sure you are running Mac OS X 13.2 (Ventura) or later. Earlier versions of Mac OS may only partially work.  But, let me know what you find!

2. Install SquareDesk by first double-clicking on the `SquareDesk_<version>.dmg` file. Then, drag the SquareDesk icon to the Applications icon.  This makes a copy of SquareDesk in your Applications folder.

3. If you ever need to uninstall, just drag SquareDesk from your Applications folder to the Trash.

## Start using SquareDesk

### Optional Startup Wizard

There is an optional “Startup Wizard” to help you create the main Music Directory and subdirectories, and to copy some initial MP3 files into it. Select File > Startup Wizard... to get step-by-step help with the initial setup. You generally won't need to do this more than once.

Note that the Startup Wizard won't actually do anything until you click on “Done” on the last page of the wizard.

### Manual Startup

1. When you first start up SquareDesk, it will create a "Music Directory" for you, called "/Users/&lt;your user name&gt;/SquareDeskMusic".  Everything that SquareDesk needs is contained in this directory.  You can change which folder is used for SquareDesk at any time (see Preferences).

2. Within that Music Directory, create the following subdirectories/folders: patter, singing, vocals, xtras. You can actually use any names you like, but the names “patter”, “singing”, “vocals”, and “xtras” are special, and will be specially colored in the music selection pane. These names and colors can be customized in the Preference dialog.

> Automatic Beat Per Minute (BPM) detection is turned off for songs in the “xtras” folder, and Loop defaults to ON for songs in the “patter” folder. It would also be a good idea to create a subdirectory called “playlists”, to hold the playlist files, which are human-readable CSV files.

3. Put some music files into the subdirectories by copying them there. 

> NOTE: You can use Aliases, if you want, to save disk space, but be sure that the alias names end in “.mp3” and not “alias”

4. Music filenames should look like this: "RR 123 – Lovin' You.mp3", where RR123 is the label and record number, and “Lovin' You” is the name of the song. If you follow this naming convention (and most of the record labels are now using this convention, or something close to it), the music selection pane will let you sort by individual fields, including label, label number, type, and title.

> If your files are the other way around, e.g. Lovin' You - RR 123.mp3, you can change the filename style in the Preferences dialog. If you use a mix of styles, there's also a “take your best guess” option that works for most filenames.

5. **Searching**: Type something into the Label, Type, or Title fields to search your music titles for matches. Anything containing the string you type will remain in the music selection pane. Note that the search fields work together – you'll only see songs where there is a match for all of the fields that are not blank. Click Clear Search to go back to showing all your music.

6. **Sorting**: Clicking on “Type”, “Label”, or “Title” in the header row in the song table will sort by that column.

7. Loading music for playback: Double-click on a music file to load it. When loaded, the title of the song (without the Label part) will appear above the time bar. 

> Note that double-clicking will not start playback immediately (unless you want it to. To do this, go to the Music menu and enable the Autostart Playback option).

8. You can then play/pause the music, and change tempo and pitch and volume independently. There's also a 3-band Equalizer (EQ) to balance the bass, midrange, and treble of your music. The Mix slider (aka “Balance”) is designed for balancing music/background vocals, where music is on the L channel, and BGV's are on the R channel (Riverboat has a number of releases that have this feature).

9. Hold down the Control key and click on a song (or Right click on a song), then select “Reveal in Finder” (Mac OS X) to open the folder containing that song.

10. Most functions are also found in the pull-down menus at the top. In addition, there are keyboard shortcuts for most common operations (see the Keyboard Shortcuts section below).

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

This Preferences tab is now obsolete, and the controls in this pane are no longer functional.

## Music Tab (Dark Mode)

![DarkMusicTab](https://github.com/mpogue2/SquareDesk/assets/6316003/fece1ea0-b9b6-4112-b1d9-b170155d9362)

1. **Song Title**: name of the currently-loaded song 
2. **Time-in-song/Length**: where the playback head is right now, and the total length of the song (minutes:seconds)
3. **STOP button**: stops playback, and rewinds the play position to the beginning. Pressing the ESC key twice will first clear the search field, and then will stop playback.
4. **PLAY/PAUSE button**: if the player is currently NOT playing, pressing this button will begin playback. If the player is already playing, pressing this button will pause playback at the current position.
5. **Waveform Display**: you can click and drag the green playback head marker at any time to move the play position to a new spot. Clicking on the Waveform Display to the right or left of the current play position will move the play position to that spot.  Blue brackets ('[' and ']') indicate the loop points.  If Normalization is turned on (Music > Normalize Track Audio), the waveform display will reflect the new normalized audio, with peaks scaled to the 1.0 mark.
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

## Cuesheet Tab (Dark Mode)

![CuesheetTab](https://github.com/mpogue2/SquareDesk/assets/6316003/4892e24e-173a-41e4-a468-c232fc552851)

The Cuesheet tab provides a separate tab for Lyrics (or Patter) text associated with a song.  The lyrics must either be a .htm, or .html file located in the same directory as the singing call, or in a folder called "lyrics" in your music directory, with a filename that is similar to the MP3's filename (e.g. “ABC 123 - Rocky Top.htm” or “ABC 123 - Rocky Top.html” would be the cuesheets that go with “ABC 123 - Rocky Top.mp3”)

While in the Cuesheet tab, you can scroll up and down with the mouse wheel, or using Page Up/Down keys.

### Editing cuesheets
When a cuesheet is loaded, you can edit that text by clicking on the UNLOCK FOR EDITING button.  When done, click Save to save your changes, or Save As... to save your changes under a new name.

- When editing text, select the text, then click a button to change the formatting.
- To clear all formatting, select the text, then click Clear Formatting.
- Text can have only one of the following formats:  Title, Label, Artist, Header, Lyrics.
- Any text can also be made bold or italic.

> Note that SquareView uses a separate file called "cuesheet2.css" to indicate what colors are used.
SquareDesk does NOT use that file, and SquareDesk will try hard to clean up your cuesheet, by embedding
a CSS file (making each cuesheet self-contained).  SquareDesk will also delete almost all of the junk 
that MS Word adds when converting a Word doc to HTML.

## SD Tab (Dark Mode)

![SDTab](https://github.com/mpogue2/SquareDesk/assets/6316003/a821f969-9538-49f6-9d8b-6603ac609a94)

TBD

## Reference Tab (Dark Mode)

![ReferenceTab](https://github.com/mpogue2/SquareDesk/assets/6316003/5258de4b-f453-4033-a2c1-dd57716767c1)

TBD

## Music Tab (Light Mode, compatibility with older versions of SquareDesk)

![image](https://user-images.githubusercontent.com/6316003/227836051-442fd8bd-cf7d-4443-ac3f-863c0b3ecb1a.png)

### Music controls

1. **STOP button**: stops playback, and rewinds the play position to the beginning. Pressing the ESC key twice will first clear the search fields, and then will stop playback.
2. **PLAY/PAUSE button**: if the player is currently NOT playing, pressing this button will begin playback. If the player is already playing, pressing this button will pause playback at the current position.
3. **PREVIOUS/NEXT SONG buttons**: stops playback, and loads the previous/next song visible in the song list.
4. **Music slider**: you can click and drag the music slider button at any time to move the play position to a new spot. Clicking on the music slider to the right or left of the current play position will move the play position to that spot.  Blue brackets ('[' and ']') indicate the loop points, which can be set on the Patter tab.
5. **Tempo slider**: changes the tempo, without changing the pitch. This setting is remembered on a per-song basis.
6. **Pitch slider**: changes the pitch, without changing the tempo. This setting is remembered on a per-song basis.
7. **Volume slider**: changes the volume of the song. Note that the main system volume control will affect the volume of all songs. This setting is remembered on a per-song basis.
8. **Mix slider**: changes the balance between the L and R channels.
9. **Type, Label, Title fields**: typing anything in these fields will narrow the search. Press ESC
once or press the Clear Search button to clear this field.
10. **Three-band EQ sliders (B/M/T)**: changes the Bass, Midrange, and Treble. These settings
are remembered on a per-song basis.
11. **VU meter**: shows the instantaneous audio output level (Green = OK, Red = High)
12. ** Time-in-song/Song length**: shows where you are (minutes:seconds) within the song
13. **Patter Timer**: shows how much time you've been playing patter. Click once on the “MM:SS” (when visible) to reset the Patter Timer to zero, or press the STOP button, or press the PERIOD key on the keyboard.  Automatically becomes an automatic **Break Timer**, when the song is no longer playing for at least 30 seconds.
14. **Music list**: shows all of the music in your Music Directory. Click on a column heading to
sort that column. Right click (or Control-click) on a song to get a song-specific context menu (e.g. add to playlist, or reveal in Finder).
15. **Analog/digital clock**: When clock coloring is enabled, shows (by color) around the edge of the analog clock what you've been playing and when.  This is another way to see how long a break has been going on, or whether you're behind on your current tip schedule.

### Playlists (the “#” column in the song list)

A Playlist is an ordered list of songs, saved in a Playlist File (a CSV file, so it's human-readable).

You can put Playlists anywhere you like on your hard drive, but remember that they contain the full pathname to your songs. If you move the songs themselves, your current playlists will not find them.

To **add an item** to a Playlist, or to move an existing song to the top/bottom of a Playlist, you can either:
1. Select Playlist > Add to Playlist > at TOP (Mac OS shortcut: ⇧ ⌘ ←)
2. Select Playlist > Add to Playlist > at BOTTOM (Mac OS shortcut: ⇧ ⌘ →)
3. Right Click (or Control-click) on a song: Add to TOP of Playlist
4. Right Click (or Control-click) on a song: Add to BOTTOM of Playlist
5. Manually add a number to a song in the “#” column.

NOTE: You'll need to click on the blank area in a cell, and then click again a few seconds later (it works just like you change a filename in the Finder/Explorer).

After setting some numbers, you probably want to click on the # column header to sort by number. Songs will be written to the Playlist in “#” order.

Once an item on the Playlist is selected, you can easily **move it up/down** in the playlist order:
1. Select Playlist > Move song > UP in Playlist (Mac OS shortcut: ⇧ ⌘ ↑)
2. Select Playlist > Move song > DOWN in Playlist (Mac OS shortcut: ⇧ ⌘ ↓)
3. Right Click (or Control-click) on a song: Move to TOP of Playlist
4. Right Click (or Control-click) on a song: Move UP in Playlist
5. Right Click (or Control-click) on a song: Move DOWN in Playlist
6. Right Click (or Control-click) on a song: Move to BOTTOM of Playlist

To **remove an item** from the Playlist:
1. Select Playlist > Remove from Playlist (Mac OS shortcut: ⇧ ⌘ ⌫ )
2. Right Click on a song: Remove from Playlist

> HINT: You could put the same number on more than one song, but when that Playlist loads again, the order might not be the same. It's a lot more predictable to give each song in the Playlist a unique number.

To **go to the next/previous song** in the Playlist:
1. Click on the >>| button to go to the next song in the song list. 
2. Click on the |<< button to go to the previous song in the song list.

> NOTE: These buttons do not go to the next numbered song, they go to the next song in the currently visible sort order. If you want to go to the next song in playlist, make sure that the songs are sorted by the “#” column.

To **clear** the Playlist:
1. Select Playlists > Clear Playlist to clear all the Playlist numbers. The Tempo and Pitch you've selected in the current session are not affected.
   
> Hint: You could setup a playlist for each Club you call for, or try the Sessions feature.

## Lyrics/Patter tab

![image](https://user-images.githubusercontent.com/6316003/227836178-5432d4e0-f914-43fd-b5de-49656873e621.png)

The Lyrics tab provides a separate tab for Lyrics (or Patter) text associated with a song.  Currently, the lyrics must either be:

1. a .htm, or .html file located in the same directory as the singing call, or in a folder called "lyrics" in your music directory, with a filename that is similar to the MP3's filename (e.g. “ABC 123 - Rocky Top.htm” or “ABC 123 - Rocky Top.html” would be the cuesheets that go with “ABC 123 - Rocky Top.mp3”), or

2. [MAC ONLY] embedded in the MP3 file itself (NOTE: iTunes/Mac can add lyrics to an MP3 file: select the file, right click and choose Get Info, and click on the Lyrics tab).

In either case, if lyrics are available, the “Lyrics” tab will change to “*Lyrics” (with a star) to indicate that lyrics are available.  Click on the Lyrics tab to view the lyrics.  While in the Lyrics tab, you can scroll up and down with the mouse wheel, or using Page Up/Down keys.

### Downloading matching cuesheets
To download lyrics that might match your singing calls, you don't have to download all the lyrics for all singing calls.  Choose File > Download Matching Cuesheets..., and we'll check to see which cuesheet/lyrics files might match, and we'll download them for you, to the <MusicDirectory>/lyrics/downloaded folder.

If more than one cuesheet/lyrics file name matches the currently loaded song, all of the matches are available in a dropdown menu on the Lyrics/Patter tab.  Choose the one you want, and SquareDesk will remember your choice the next time that song is loaded.  

The matching function is "fuzzy", that is, the cuesheet name does not need to be an exact match to the MP3 filename.  Any name that is "close" will show up in the dropdown menu.  You have some control over this in Preferences.  If "Music Names" is set to "Best Guess", then all of the following will probably match to "ABC 123 - Rocky Top.mp3":

- "ABC123-Rocky Top (fast).htm"
- "Rocky Top - ABC123.html"
- "This is Rocky Top.htm"

### In and Out points
On the Lyrics tab, you can also set end-of-Introduction (“Intro”)  and start-of-last-section (“Outro” = opposite of “Intro”) points for singing calls. By doing so, the colors that indicate which verse you're in will show the correct times.  These settings will be remembered on a per-song basis.

### Loop points for patter
When a Patter song is loaded, the "Lyrics" tab becomes the “Patter” tab.  You can have text associated with Patter songs, using the same file naming scheme as for Lyrics.  If Patter is loaded, the Intro/Outro buttons become Start and End Loop buttons.  

Use the Test Loop button to hear the last 5 seconds of patter before the End Loop point, and to hear the jump back to the Start Loop point.  This is a fast way to check for a "seamless" loop. Use the numeric loop fields to set the loop points accurate to the millisecond.

### Editing cuesheets
When Lyrics/Patter text is loaded, you edit that text, by clicking on the UNLOCK FOR EDITING button.  When done, click Save As... to save your changes under a new name.

- When editing text, select the text, then click a button to change the formatting.
- To clear all formatting, select the text, then click Clear Formatting.
- Text can have only one of the following formats:  Title, Label, Artist, Header, Lyrics.
- Any text can also be made bold or italic.

> Note that SquareView uses a separate file called "cuesheet2.css" to indicate what colors are used.
SquareDesk does NOT use that file, and SquareDesk will try hard to clean up your cuesheet, by embedding
a CSS file (making each cuesheet self-contained).  SquareDesk will also delete almost all of the junk 
that MS Word adds when converting a Word doc to HTML.

## SD tab

![image](https://user-images.githubusercontent.com/6316003/227836307-0a685439-d79f-4fd4-a240-04f391cba55b.png)

TBD

## Dance Programs tab

![image](https://user-images.githubusercontent.com/6316003/227836356-d6125255-a734-4ef4-b7fe-b31ac6a3c08d.png)

It is convenient to track what you've taught in your classes using the Dance Programs tab. If you have a custom teaching order, create a file in <MusicDirectory>/Reference/XXX.YYYY.txt, where 0XX is a three-digit number starting with zero, and YYY is the name of the teaching order.

The XXX number determines the order in the Dance Program dropdown list. The YYY is the name that will appear in the dropdown list.
Inside that file, each line should have a Teach order number/name, a comma, and the name of the call.

For example, `010.Blast Class.txt` might look like this:

`1, Circle Left / Circle Right`

`2, Forward and Back`

`3, Dosado / Dosado to a Wave`

`4, Swing`

Click on a checkbox to mark that call taught. The date will be automatically recorded.
Click Clear Checks, to clear all of the checkmarks (e.g. if the class is starting again).

## Reference tab

![image](https://user-images.githubusercontent.com/6316003/227836390-4492f605-c045-4955-baa7-05e6c794add7.png)

A .txt, .pdf, or .htm file placed into <MusicDirectory>/reference will show up here. Each file will show up as a separate tab. If your filename starts with a three digit number starting with “1”, you can control the order that the documents will show up as tabs. For example, “100.Basic Definitions.pdf” (a Callerlab definitions document) would show up as the first tab.
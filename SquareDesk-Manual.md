## Overview:

SquareDesk is a "Square Dance Caller's Helper", containing a fully-featured music player, lyrics/cuesheet editor, and a sequence designer. SquareDesk contains a powerful MP3 player with independent pitch and speed controls, a quick-search facility, a 3-band equalizer, and a powerful automatic timer capability. It also provides a built-in copy of “sd”, one of the best square dance sequence designers available, adding a graphical view of the square. The Reference tab provides access to TXT, PDF, and HTML files, and you can even run a local copy of Taminations here, if you want to. SquareDesk is native on Mac OS X and Linux, so it's fast and responsive. SquareDesk is also free (as in beer).

The source code is now available as Open Source on GitHub, under GPL2/GPL3 licenses, so that others can develop new features as well.

I'm looking for general comments, specific comments, suggestions, and especially bug reports.  Any feedback you can provide would be helpful!

## Prerequisites:

- Mac OS
Intel X86 Mac system + Mac OS X (Big Sur or later)
Apple Silicon M1 Mac system + Mac OS X (Ventura or later)

- Linux (coming soon)

- Windows (no longer supported -- contact me if you are interested in supporting it!)

## Getting started (Mac OS X):

1. If you have an Intel Mac, make sure you are running Mac OS X 11.7 (Big Sur) or later.  If you have an Apple Silicon M1 Mac, make sure you are running Mac OS X 13.2 (Ventura) or later. Earlier versions of Mac OS may only partially work.  But, let me know what you find!

2. Install SquareDesk by first double-clicking on the `SquareDesk_<version>.dmg` file. Then, drag the SquareDesk icon to the Applications icon.  This makes a copy of SquareDesk in your Applications folder.

3. If you ever need to uninstall, just drag SquareDesk from your Applications folder to the Trash.

## Start using SquareDesk (MacOS)

### Optional Startup Wizard

There is an optional “Startup Wizard” to help you create the main Music Directory and subdirectories, and to copy some initial MP3 files into it. Select File > Startup Wizard... to get step-by-step help with the initial setup. You generally won't need to do this more than once.

Note that the Startup Wizard won't actually do anything until you click on “Done” on the last page of the wizard.

### Manual Startup

1. When you first start up SquareDesk, it will create a "Music Directory" for you, called "/Users/<your user name>/SquareDeskMusic".  Everything that SquareDesk needs is contained in this directory.  You can change which folder is used for SquareDesk at any time (see Preferences).

2. Within that Music Directory, create the following subdirectories/folders: patter, singing, vocals, xtras. You can actually use any names you like, but the names “patter”, “singing”, “vocals”, and “xtras” are special, and will be specially colored in the music selection pane. These names and colors can be customized in the Preference dialog.

> Automatic Beat Per Minute (BPM) detection is turned off for songs in the “xtras” folder, and Loop defaults to ON for songs in the “patter” folder. It would also be a good idea to create a subdirectory called “playlists”, to hold the playlist files, which are human-readable CSV files.

3. Put some music files into the subdirectories by copying them there. 

> NOTE: You can use Aliases, if you want, to save disk space, but be sure that the alias names end in “.mp3” and not “alias”

4. Music filenames should look like this: "RR 123 – Lovin' You.mp3", where RR123 is the label and record number, and “Lovin' You” is the name of the song. If you follow this naming convention (and most of the record labels are now using this convention, or something close to it), the music selection pane will let you sort by individual fields, including label, label number, type, and title.

> If your files are the other way around, e.g. Lovin' You - RR 123.mp3, you can change the filename style in the Preferences dialog. If you use a mix of styles, there's also a “take your best guess” option that works for most filenames.

5. **Searching**: Type something into the Label, Type, or Title fields to search your music titles for matches. Anything containing the string you type will remain in the music selection pane. Note that the search fields work together – you'll only see songs where there is a match for all of the fields that are not blank. Click Clear Search to go back to showing all your music.

6. **Sorting**: Clicking on “Type”, “Label”, or “Title” in the header row in the song table will sort by that column.

7. Loading music for playback: Double-click on a music file to load it. When loaded, the title of the song (without the Label part) will appear above the time bar. 

> Note that double-clicking will not start playback immediately (unless you want it to, see the Autostart Playback feature below).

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

## Music Tab

TBD

## Lyrics/Patter tab

TBD

## SD tab

TBD

## Dance Programs tab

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

A .txt, .pdf, or .htm file placed into <MusicDirectory>/reference will show up here. Each file will show up as a separate tab. If your filename starts with a three digit number starting with “1”, you can control the order that the documents will show up as tabs. For example, “100.Basic Definitions.pdf” (a Callerlab definitions document) would show up as the first tab.
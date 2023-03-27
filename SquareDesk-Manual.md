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

Automatic Beat Per Minute (BPM) detection is turned off for songs in the “xtras” folder, and Loop defaults to ON for songs in the “patter” folder. It would also be a good idea to create a subdirectory called “playlists”, to hold the playlist files, which are human-readable CSV files.

3. Put some music files into the subdirectories by copying them there. 

NOTE: You can use Aliases, if you want, to save disk space, but be sure that the alias names end in “.mp3” and not “alias”

4. Music filenames should look like this: "RR 123 – Lovin' You.mp3", where RR123 is the label and record number, and “Lovin' You” is the name of the song. If you follow this naming convention (and most of the record labels are now using this convention, or something close to it), the music selection pane will let you sort by individual fields, including label, label number, type, and title.

If your files are the other way around, e.g. Lovin' You - RR 123.mp3, you can change the filename style in the Preferences dialog. If you use a mix of styles, there's also a “take your best guess” option that works for most filenames.

5. **Searching**: Type something into the Label, Type, or Title fields to search your music titles for matches. Anything containing the string you type will remain in the music selection pane. Note that the search fields work together – you'll only see songs where there is a match for all of the fields that are not blank. Click Clear Search to go back to showing all your music.

6. **Sorting**: Clicking on “Type”, “Label”, or “Title” in the header row in the song table will sort by that column.

7. Loading music for playback: Double-click on a music file to load it. When loaded, the title of the song (without the Label part) will appear above the time bar. 

Note that double-clicking will not start playback immediately (unless you want it to, see the Autostart Playback feature below).

8. You can then play/pause the music, and change tempo and pitch and volume independently. There's also a 3-band Equalizer (EQ) to balance the bass, midrange, and treble of your music. The Mix slider (aka “Balance”) is designed for balancing music/background vocals, where music is on the L channel, and BGV's are on the R channel (Riverboat has a number of releases that have this feature).

9. Hold down the Control key and click on a song (or Right click on a song), then select “Reveal in Finder” (Mac OS X) to open the folder containing that song.

10. Most functions are also found in the pull-down menus at the top. In addition, there are keyboard shortcuts for most common operations (see the Keyboard Shortcuts section below).


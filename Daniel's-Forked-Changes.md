# External Scripts

### **`screenrun.sh`**
- I've copied [the screen script from Evennia](https://github.com/evennia/evennia/blob/master/bin/unix/evennia-screen.sh) and modified it to to launch the MusicBot in a virtual environment AND in a screen. Super useful if you don't want to glut up the global Python library repository, and you want to let MusicBot run as a debug-able psuedo service.
### **`config/buildauto.py`**
- To do with the APL feature (see below), this script rebuilds `config/autoplaylist.txt` based on the individual playlists stored in `config/pls/`

# Code Patches

## Achaean API
I've begun working on a separate module called `achaea.py`. This is intended to make REST API calls to [Achaea's](http://www.achaea.com) [Symfony engine](https://www.achaea.com/api/). The resulting json data is subsequently formatted and dumped into the Discord channel from which the MusicBot is controlled.
### **`!awho`**
- Show [current list of players logged in](https://www.achaea.com/api/characters.json).
### **`!ahonours <name>`** 
- Show character information for [a specific player](https://www.achaea.com/api/characters/samakhulis.json). Also provides a link to their official character page.
- This also downloads a character's "[banner](https://www.achaea.com/news/?game=Achaea&section=announce&number=4090)" as audio_cache/banner.png, then upload into the Discord chat before sending the text-based version.

## Autoplaylist Manipulation (APL)
Picking up where the MusicBot author left off, I've worked in my own version of a playlist selection and manipulation system. At this point, config/autoplaylist.txt can be rebuilt from a list of text files in config/pls/, and each of these can be invoked as the current "autoplaylist" which filters the selection of random songs played when nothing is queued.
### **`!apl`** 
- List all .txt files in config/pls/
### **`!apl <filename.txt>`** 
- Load .txt file from config/pls/ to act as the autoplaylist.
### **`!apl all`** 
- Load config/autoplaylist.txt (this is the default on startup).

## Play History and Scrobbling
It's nice to let Discord play all your music as if it were a full-fledged media player. However, I also like aggregating ("scrobbling") songs to [Last.FM](https://last.fm). Why can't I have both?

Currently this writes to a song playback log: a simple text file which stores timestamp and entry title. If formatted ideally, this results in a history entry such as `1507146913|Bastille - Pompeii`. This entry can be pasted directly into the "User Album" on (my website)[https://home.ppsstudios.com/lastfm.php] and subsequently scrobbled to Last.fm.

My plan is to replace this with direct API calls to Last.fm.
* Process a Last.FM API Key/Secret and generate OAuth2 tokens for Discord users (via private messages and stored in a server-side database).
* Monitor time elapsed percentage (See Miscellaneous Changes).
* Scrobble when time elapsed percentage exceeds a configurable percentage. This protects against tracks that are skipped.
* All users that are 1) in the Music channel and 2) have generated an API token will have the playing track scrobbled to their account.

## Miscellaneous Changes
### **`!np`**
- now displays entry URL (which in Discord expands to a pretty little playable control box for Youtube videos).
- displays percentage of the song elapsed. This is in preparation for Last.FM scrobbling.

## Fixes
* Bring in [@pkajan](https://github.com/pkajan)'s [fix](https://github.com/pkajan/MusicBot/commit/a4b7f0744fbad8368ab02a5b74b111c2ab5b90d9) for [Bug #1360](https://github.com/Just-Some-Bots/MusicBot/issues/1360)
* Comment out nonsense `raise ValueError()` in `player.py` `resume()`.
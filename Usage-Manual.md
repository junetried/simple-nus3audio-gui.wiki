![Main program](https://github.com/EthanWeegee/simple-nus3audio-gui/blob/main/images/with%20file.png)
# UI Reference
## File
### New
Reset the state of the application.
### Open nus3audio
Browse to open a nus3audio file and load the contents.
### Save nus3audio
Overwrite the currently opened nus3audio file. Opens a file dialog if none is currently open.
### Save nus3audio as
Browse to save the open nus3audio to a new location.
### Export single sound
Export the selected sound to a format of `.wav.`, `.idsp`, or `.lopus`.
### Export all
Export all sounds in a nus3audio to `.wav` format.
### Quit
Close the application. Please remember to save your work!
## Edit
### Add sound
Adds a blank sound to the list.
### Remove selected sound
Remove the selected sound from the list.
### Sound properties
Edit the properties of the selected sound. See [Editing Sound Properties](#editing-sound-properties).
### Replace single sound
Browse to open an audio file to replace the currently selected sound with.

The audio file can be a format of `.ogg` (Vorbis, not Opus), `flac`, `.wav`, `.mp3`, `.idsp`, or `.lopus`.
### Configure VGAudioCli path
Change the path to the VGAudioCli executable.
### Configure .NET runtime path
Change the path to the .NET runtime executable. See [Setup/For non-Windows users](https://github.com/EthanWeegee/simple-nus3audio-gui/wiki/Setup#for-non-windows-users).

This option is exclusive to non-Windows platforms.
## Playback
### Play
Play the currently selected sound. See [Playback Limits](#playback-limits).
### Stop
Stop the current playback.
# Editing Sound Properties
![Appearance of the Properties window](https://github.com/EthanWeegee/simple-nus3audio-gui/blob/main/images/properties.png)
## Name
The unique name of the sound.
## Loop
Toggle looping of the sound.

When the sound plays, it will play from start to the end of the loop and continue from the beginning of the loop. The beginning of the loop must be placed before the end of the loop.

Loop positions are measured in samples. It is recommended that you use [Audacity](https://www.audacityteam.org/) for creating and testing loops.

If resampling has occurred, samples will be different from the input file. See [Sample Rate Limits](#sample-rate-limits).

Loop data is currently not read from nus3audio files when opening. If a nus3audio file is opened and then overwritten, the loop configuration is lost.
## Format
IDSP or LOPUS choices.

IDSP is used for lower-quality sound effects. LOPUS is used for high-quality music.
# Notes
## Playback Limits
Playing audio will play the audio in its entirety once and stop. It will *not* preview a loop, can *not* be used to seek, and can *not* be paused.

If you are creating loops, it is recommended that you use [Audacity](https://www.audacityteam.org/) for creating and testing loops.
## Sample Rate Limits
The LOPUS format requires a specific sample rate, one of:
- 8 kHz
- 12 kHz
- 16 kHz
- 24 kHz
- 48 kHz

If an opened audio file does not match one of these sample rates, it is first resampled to the next highest sample rate (or 48 kHz if the sample rate exceeds this range). This shouldn't noticeably affect audio, but is important to keep in mind if working with looping.

If your audio sample rate is not one of these values, you can [export](#export-single-sound) the audio after replacing it to get the now-resampled file.
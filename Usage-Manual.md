![Main program](https://github.com/EthanWeegee/simple-nus3audio-gui/blob/main/images/with%20file.png)
# UI Reference
## Seekbar
The seekbar will show the position of playing audio relative to the full length of the audio. If a loop is set and the end point is before the end of the audio, the seekbar will instead be relative to the length from the beginning of the loop *to the end of the audio.*

The seekbar is interactable. Click and drag to move the slider, and playback will 'seek' to the new position.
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

Loop positions are measured in samples. It is recommended that you use [Audacity](https://www.audacityteam.org/) for creating and finalizing loops.

If resampling has occurred, samples will be different from the input file. See [Sample Rate Limits](#sample-rate-limits).

Loop data is currently only read from nus3audio files when opening **if** vgmstream is properly configured and working. If vgmstream fails to read the metadata for any reason (the path is configured wrong, vgmstream crashed, etc.) the error will be silently ignored and the loop will not be present.
## Format
These choices:

- **IDSP**, used for lower-quality sound effects
- **LOPUS**, used for high-quality music
- **BIN**, used for any binary data that isn't audio (See [Binary Data](#binary-data))
# Notes
## Sample Rate Limits
The LOPUS format requires a specific sample rate, one of:
- 8 kHz
- 12 kHz
- 16 kHz
- 24 kHz
- 48 kHz

If an opened audio file does not match one of these sample rates, it is first resampled to the next highest sample rate (or 48 kHz if the sample rate exceeds this range). This shouldn't noticeably affect audio, but is important to keep in mind if working with looping.

If your audio sample rate is not one of these values, you can [export](#export-single-sound) the audio after replacing it to get the now-resampled file.
## Binary data
If any file imported (from a nus3audio or otherwise) fails to decode using vgmstream or VGAudioCli for any reason (it isn't audio, there was an error decoding, etc.), it will fall back to binary format. The error that was generated will be printed to stderr, but not presented otherwise.

Binary data can be saved back to the nus3audio safely, but cannot be played as audio or looped. Loop configuration is disabled while binary format is selected.
Download the [latest release of simple-nus3audio-gui](https://github.com/EthanWeegee/simple-nus3audio-gui/releases/latest) and extract it somewhere. VGAudioCli is bundled from a build found [here](https://ci.appveyor.com/project/Thealexbarney/VGAudio/build/artifacts) and will be required.

Run simple-nus3audio-gui. Now you may use the software.

### For non-Windows users

VGAudioCli is a command-line Windows-only tool using dotnet. To play the idsp-format files found in nus3audio files, or to import files of another type, VGAudioCli is required.

Fortunately, you can run the tool using Mono, dotnet (Microsoft's own runtime), or WINE. It is recommended to use Mono, as WINE's overhead adds a long delay each time VGAudioCli is run. On first start, the program will try to find `mono` or `dotnet` in the PATH before using `wine`. One of these three should be installed to run VGAudioCli.

In order to change the runtime after the first start, go to `Edit` → `Configure .NET runtime path` and set the path here.

### For MacOS users

I haven't tested this program on MacOS. With that in mind, this program should still work in MacOS, provided you have the prerequisite described above. If it doesn't, please open [an issue](https://github.com/EthanWeegee/simple-nus3audio-gui/issues) describing what went wrong.
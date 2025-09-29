# Download
[Audiowaveform](https://github.com/bbc/audiowaveform) is the preferred binary by default. In case FFprobe is desired, it may be downloaded [here](https://github.com/regorxxx/foobar2000-assets/tree/main/binaries) since it is not bundled with the package. It can be installed easily following the steps below.

# Install
Download '_binaries_x[architecture].zip', depending on your OS architecture (x86 or x64). Decompress it to your foobar2000 profile folder so it puts everything into '[PROFILE FOLDER]\binaries'. It should look like this:
* On x64 systems: executable at '[PROFILE FOLDER]\binaries\ffprobe\ffprobe.exe'
* On x86 systems: executable at '[PROFILE FOLDER]\binaries\ffprobe\ffprobe_32.exe'


Unix-like systems, using wine, will probably require to use the 32 bit executable.

# Setting
Using the configuration menu or panel, set the binary type to 'ffprobe'.

From now on, any new track will be analyzed using it (previously analyzed tracks will be required to be re-analyzed).
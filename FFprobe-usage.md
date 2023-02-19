# Download
[Audiowaveform](https://github.com/bbc/audiowaveform) is the preferred binary by default. In case FFprobe is desired, it may be downloaded [here](https://ffmpeg.org/download.html).

# Install
* On x64 systems: Copy 'ffprobe.exe' to '[SCRIPTS FOLDER]\helpers-external\ffprobe\ffprobe.exe'.
* On x32 systems: Copy 'ffprobe.exe' to '[SCRIPTS FOLDER]\helpers-external\ffprobe\ffprobe_32.exe'.

Unix-like systems, using wine, will probably require to use the 32 bit executable.

# Setting
Using the configuration menu or panel, set the binary type to 'ffprobe'.

From now on, any new track will be analyzed using it (previously analyzed tracks will be required to be re-analyzed).
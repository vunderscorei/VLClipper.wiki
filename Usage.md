# Using VLClipper
<img width="602" alt="Main Window" src="https://github.com/vunderscorei/VLClipper/assets/101879119/d9ed1c5b-9e17-42fa-a970-49358baf0026">

# The Basics
If you don't care about the nitty-gritty, and just want a clip a DVD with no headaches, you only need to follow a few steps. Open VLClipper and press the 'Open VLC' button. Now open and play your DVD like normal in the new VLC window. When you want to make a capture, choose an output file with the 'Browse' button, and then press capture. The video will pause (don't press play), VLClipper will do the rest, and will throw an alert once it's done.

# The Not-So-Basics
## Timing
The Timing menu allows you to specify how long you want the outputted clip to be, in either seconds or frames. If the inputted time is longer than the remaining time in the currently playing title, VLClipper will simply capture to the end of said title. Due to the way HandBrake works under the hood, selecting seconds instead of frames will result in the start and end times being rounded to the nearest whole second. If frames are instead selected, the capture will start on the exact frame the video pauses at.

## Output File
Currently, VLClipper supports exporting clips as either MKV or MP4 files. The actual underlying video and audio codecs however, are specified by the `--encoder` and `--aencoder` arguments in the Advanced Handbrake Parameters section.

## Advanced Handbrake Options
Under the hood, VLClipper's clipping is powered by HandBrake, an incredibly powerful video encoding tool. While only a few of HandBrake's options have been broken out into their own menu options, anything else can be entered as a raw HandBrake argument in the "Advanced HandBrake Parameters" box, visible if you click "Show More..."

## The Terminal
Built into VLClipper is a log which shows the outputs of the HandBrake process. To see the outputs of any of the other spawned processes (or to see any runtime errors), VLClipper needs to be run from a command line. The terminal updates once every 100 milliseconds. Experiments with running it much faster caused the entire UI to hang.

## The Capture Button
When you press the Capture button, your video will pause, and the HandBrake encode will begin. Try not to unpause the video, as everything will slow to a crawl if both VLC and HandBrake are trying to read from the disc at the same time. In theory VLClipper should stop multiple encodes from running at the same time, but this is glitchy, so don't press Capture again until the first encode is done. Currently, there is no way to cancel an encode. If you quit VLClipper while an encode is running, it will ask the process nicely to cancel, but this doesn't always work, and the encode may run to completion as a background process.

## What's Actually Captured
Currently, VLClipper grabs only the currently active audio track. If a subtitle track is active, it's burned in. Currently, multiple audio tracks and soft subs are not supported.

## How It All Works
VLClipper is really nothing more than three programs (VLC, Python-Telnet-VLC, and HandBrakeCLI).

When you first open VLClipper, not much is happening until you press 'Open VLC'. When you do, two things happen. First, VLClipper opens VLC as a child process in 'Telnet Interface' mode. This launches a normal-looking copy of VLC, but exposes a Telnet port for remote control of the application. By default, it does this on port 8000. Next, it uses the Python-Telnet-VLC library to establish a telnet connection between VLClipper and the VLC instance, allowing VLClipper to control the attached VLC process (but not any other ones you may open).

VLClipper then does nothing while the user starts watching their DVD in VLC. Once the user has found what they're looking for, and presses 'Capture' in VLClipper, it comes to life again, and takes control. VLClipper first pauses the video, and then sends a request to VLC to get the current state of the video stream. The response is decoded to determine the current disc mount point, DVD title number, timestamp, plus the active audio and subtitle tracks. This is then combined with the provided parameters from the user (clip length, output file) and a HandBrake command to encode the clip directly off the DVD is formed.

VLClipper than spawns a HandBrakeCLI process using the above command, and pipes its output into the VLClipper 'terminal'. There's some weird multi-threaded code going on here to update the terminal in (almost) real time because Tkinter is exclusively single-threaded. Finally, once the HandBrakeCLI job completes, VLClipper throws an alert to the user to let them know their clip is ready.
In the beginning you should have a file you want to play in a web page or in a mobile application using adaptive streaming instead of progressive download.

The first thing you need is [*ffmpeg*](https://ffmpeg.org/download.html). A free tool.

The basic command to use to create each of the needed file should be something similar to:
```bash
fmpeg -i [input file] -vf "scale=w=1280:h=720" \
-codec:v libx264 -profile:v high -level 31 -b:v 750 \
-r 25 -g 50 -sc_threshold 0 -x264opts ratetol=0.1 \
-minrate 750 -maxrate 750 -bufsize 750 \
-b:a 96k -codec:a aac -profile:a aac_low -ar 44100 -ac 2 mg_750.mp4
```
The above command 
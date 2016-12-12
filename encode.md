In the beginning you should have a file you want to play in a web page or in a mobile application using adaptive streaming instead of progressive download.

The first thing you need is ffmpeg. A free tool.



fmpeg -i <b>"[your file path]"</b> -vf "scale=w=<b>1280</b>:h=<b>720</b>" \
-codec:v libx264 -profile:v high -level 31 -b:v <b>750</b> \
-r 25 -g 50 -sc_threshold 0 -x264opts ratetol=0.1 \
-minrate <b>750</b> -maxrate <b>750</b> -bufsize <b>750</b> \
-b:a 96k -codec:a aac -profile:a aac_low -ar 44100 -ac 2 mg_750.mp4

</pre>
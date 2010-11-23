##Install stuff

<pre><code>sudo apt-get install ffmpeg transcode ivtv-utils gstreamer0.10-x gstreamer-tools gstreamer0.10-plugins-good</code></pre>

##GStreamer pipeline

Here's a gst pipeline which will both display video and save it to disk:

    gst-launch v4l2src ! 'video/x-raw-yuv,width=720,height=480,framerate=30000/1001' ! \
        tee name=t_vid ! queue ! videoflip method=horizontal-flip ! \
        xvimagesink sync=false t_vid. ! queue ! \
        videorate ! 'video/x-raw-yuv,framerate=30000/1001' ! deinterlace ! queue ! mux. \
        alsasrc ! audio/x-raw-int,rate=48000,channels=2,depth=16 ! queue ! \
        audioconvert ! queue ! mux. avimux name=mux ! \
        filesink location=test.avi

##Todos:

- Fix audio (currently no audio devices are detected and trying to use alsasrc throws an error)
- Variable zoom speeds
- Write encoding daemon
- Web interface to videos
- Figure out why video needs to be started before daemon
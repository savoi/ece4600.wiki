# Vision System #

The vision system consists of two cameras attached to the robot to
provide the operator with a view of their surroundings. Footage is
streamed back to the operator station via WiFi.

### Cameras ###

Two USB cameras give the operator means to navigate the arena comfortably. The primary forward-driving camera is mounted on the manipulator arm which has pan and tilt capabilities. The secondary camera is fixed to the back-side of the chassis to give the operator a rear view. Currently, we are using a _Logitech C525 Webcam_ [(see specifications)](http://support.logitech.com/product/hd-webcam-c525) for the primary camera and a _PlayStation Eye_ for the secondary camera. Both cameras are UVC-compliant and are accessible from GStreamer via the V4L2 (Video 4 Linux 2) driver API. 

### GStreamer ###

GStreamer is used to set up the stream connection. For a light introduction, read this
[GStreamer tutorial](http://www.z25.org/static/_rd_/videostreaming_intro_plab/). The operator station uses a VLC wrapper library to playback the streams. In order to stream from GStreamer to VLC, an 
[SDP](http://en.wikipedia.org/wiki/Session_Description_Protocol) file is required on the client-side. The SDP file describes the parameters of the incoming stream and handles session initialization.

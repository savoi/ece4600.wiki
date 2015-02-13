Vision System
=====================

The vision system consists of two cameras attached to the robot to
provide the operator with a view of their surroundings. Footage is
streamed back to the operator station via WiFi.

gstreamer is used to set up the stream connection. For a light
introduction, read this
[gstreamer tutorial](http://www.z25.org/static/_rd_/videostreaming_intro_plab/).

The operator station uses a VLC wrapper library to playback the
streams. In order to stream from gstreamer to VLC, an 
[SDP](http://en.wikipedia.org/wiki/Session_Description_Protocol) file
is required on the client-side. The SDP file describes the
parameters of the incoming stream and handles session initialization.

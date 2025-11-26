# TinyML
These are demo programs for a course on TinyML at the University of Cape Coast, Ghana.

The repository is based on the examples in the [tflite micro repository](https://github.com/tensorflow/tflite-micro). There you find the following examples:
* Hello World
* memory_footprint
* mnist_lstm
* network_tester (not used)
* person_detection
* wake word demo
* recipes

In addition the _magic wand_ examples from the [TinyML book](https://zlib.pub/book/tinyml-machine-learning-with-tensorflow-lite-on-arduino-and-ultra-low-power-microcontrollers-vshhregc28o0) will be ported to the ESP32. The original version by Pete Warden can be found at 
[https://github.com/petewarden/magic_wand/tree/main](https://github.com/petewarden/magic_wand/tree/main)

The tflite micro repository now uses _bazel_ to build its programs. Some of the jupyter notebooks described in the TinyML book are not available any longer. I rebuilt these notebooks and included them in this repository.
The hardware I use is the following:
* [The ESP32-S3-FN8](https://github.com/uraich/TinyML/wiki/ESP32%E2%80%90S3%E2%80%90FN8)

This CPU board, based on the ESP32-S3 with 8 MB of PSRAM and 16 MB flash, has an OV2640 camera on board, used for the _person detection_ example, as well as a MSM261S4030H I2S microphone, needed for the _wake word_ demo.
* The WeMos ESP32-S3-FH4R2

The WeMos ESP32S3 CPU comes with 4 MBytes of flash and 2 MBytes of PSRAM. It can easily be connected to the WeMos D1 mini bus. Together with a LSM6DS3 accelerometer this provide a perfect setup for the _magic wand_ demo.

# This is work in progress and some of the programs may not work yet 

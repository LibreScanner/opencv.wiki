# Horus OpenCV

![OpenCV Logo](http://opencv.org/wp-content/themes/opencv/images/logo.png)

This is a custom version of OpenCV for Linux, that provides the following features.

* **Fixed Exposure set/get**

    V4L2 can set and get exposure from a camera, but it is not connected with Official OpenCV, giving the following error.

      `HIGHGUI ERROR: V4L: Property Exposure(15) not supported by device`

      `HIGHGUI ERROR: V4L2: Unable to get property Exposure(9963793) - Invalid argument`

      `HIGHGUI ERROR: V4L: Exposure control in V4L is not supported`

    In Horus OpenCV, if exposure is set to zero, auto-exposure is enabled. Any value greater than zero is applied to absolute exposure.

* **FPS can be changed during video acquisition**

* **Open capture object forces refresh video list**

* **Return no video when camera is hard unplugged**

* **Buffer size optimized for data acquisition speed**


Welcome to the MackensteinCAM wiki, which provides the latest software documentation!

After compilation of the source, two tools are availabe: MackensteinCALIB, which executes the OpenCV routine for calculation of camera calibration files, and MackensteinCAM, which is the core tool of the software. 

### Compilation Instructions

### Command Line Usage

The two executables can be run in the command line as follows:

MackensteinCALIBRATE -w width -h height -o cam.xml images.xml
* -w width : number of inner corners along the calibration chessboard width (9 for the provided chessboard)
* -h height : number of inner corners along the calibration chessboard height (6 for the provided chessboard)
* -o cam.xml : camera calibration file (name should document object distance, focal length and f-number)
* images.xml : XML file with paths of several images of the chessboard that were taken with the camera, which has the following style:
        <?xml version="1.0"?>
        <opencv_storage>
        <images>
        IMG_0000.JPG
        IMG_0001.JPG
        ...
        IMG_0050.JPG
        </images>
        </opencv_storage>

MackensteinCAM -rr RR.jpg -rt RT.jpg -ll LL.jpg -lt LT.jpg
* -rr RR.jpg : right image of patient’s right
* -rt RT.jpg : top image of patient’s right
* -ll LL.jpg : left image of patient’s left
* -lt LT.jpg : top image of patient’s left
* [-p path] : path to working directory
Keys
* [space] - swap image pairs
* m - search for electrode stripes
* n - search for ArUco markers
* f - calculate fundamental matrices
* e - draw epipolar lines
* t - triangulate electrode positions and write electrode and matlab files
* c - clear all points
* r - check electrode positions. Before pressing r, set electrode stripe to check (see below). Repeat pressing to walk yourself through the electrodes.
* [0-7, 8, 9] - set electrode stripe to check (0-7). 8: anatomical markers 9: ArUco markers
* s - save currently selected electrode strip/markers
* l - load coordinates for currently selected electrode strip/markers
* [left mouse] - To add electrodes manually, click once on the one, then on the other image of the displayed image pair and enter desired electrode number in command line.
Output
* an *.esf ElectrodeSet file with the electrode positions 
* an *.m MATLAB code that plots the found electrodes

### Quick Start and Example
An example of two pairs of images is provided with the source code:
* image pair of the patient’s right: RR.jpg, RT.jpg
* image pair of the patient’s left: LL.jpg, LT.jpg

### Setup


If you are interested in using MackensteinCAM and haven’t yet told us about it, please do so and send us an email: ws@evolunis.com We are very happy to help you get started.
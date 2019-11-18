## Capturing date
First of all you need to make a trajectory for your robot to move along. We assume, that's `positions/positions.json`.

It contains a json, in which you can place any information for the robot's track. For this scripts the important part is the "positions" array. It should contain **x**, **y** and **z** for each position the robot was captured in.

Secondly, we need RGBD images for each position in the folder `images`. `color_{}.png` for the RGB data and  `depth_{}.png` for the depth data (16 bit in our case).

## Setting up scripts
1. You can set a Region of Interest by modifying `configs/roi.json`
2. You need to set the matrix of intrinsic camera parameters in the `configs/camera_matrix.json`
For more details about the camera matrix please refer to  https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html

## Alternative installations
If you have another calibration object instead of a red ball, you need to modify `get_center` in either the python script or the jupyter notebook.

If it is a ball of another color, adjust the boundaries:
    saturation[(hsv[...,0] > 15) & (hsv[...,0] < 165)]=0
For our red ball it works for hue less than 15, or more than 165. So we nullify the rest of an image.

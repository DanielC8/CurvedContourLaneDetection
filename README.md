# Curved Lane Detection

Real-time curved lane detection using a webcam feed. The program captures video, detects lane edges using Canny edge detection and contour analysis, then interpolates the lane center by averaging corresponding points from the two detected lane lines.

## Features

- **Real-Time Webcam Processing**: Captures and processes video frames from the default camera.
- **Canny Edge Detection**: Identifies edges in each frame using configurable thresholds.
- **Region of Interest Masking**: Applies a rectangular mask to isolate the road area.
- **Contour-Based Lane Detection**: Filters contours by area uniqueness to identify distinct lane lines.
- **Lane Center Interpolation**: Calculates midpoints between left and right lane contours and draws a polyline representing the curved lane center.

## Project Structure

```
curvedlanedetection/
└── main.py    # All detection logic: capture, edge detection, masking, contour filtering, lane drawing
```

## How It Works

1. **Capture Frame**: Reads a frame from the default webcam (`cv2.VideoCapture(0)`).
2. **Grayscale + Edge Detection**: Converts the frame to grayscale and applies Canny edge detection (thresholds: 30, 200).
3. **ROI Mask**: Defines a rectangular region of interest and masks out edges outside it.
4. **Find Contours**: Detects external contours in the masked edge image.
5. **Filter Contours**: Removes duplicate contours whose areas fall within ±10 pixels of an existing contour's area, keeping only unique lane lines.
6. **Draw Lane Lines**: Draws the filtered contours in green on the frame.
7. **Interpolate Center**: For the two largest contours, averages corresponding (x, y) points to compute the lane center, then draws a black polyline through those midpoints.
8. **Display**: Shows the annotated frame in a window titled "Lines".

## Usage

### Run

```bash
python main.py
```

A window will open showing the webcam feed with:
- White rectangle outlining the region of interest
- Green contours on detected lane edges
- Black polyline along the interpolated lane center

Press `i` to exit.

## Functions (main.py)

All logic lives in `main.py` in a single processing loop:

| Step | OpenCV Call | Purpose |
|---|---|---|
| Grayscale conversion | `cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)` | Prepare frame for edge detection |
| Edge detection | `cv2.Canny(gray, 30, 200)` | Detect edges |
| ROI masking | `cv2.fillPoly` + `cv2.bitwise_and` | Isolate road region |
| Contour detection | `cv2.findContours(mask, RETR_EXTERNAL, CHAIN_APPROX_NONE)` | Find lane line contours |
| Contour drawing | `cv2.drawContours` | Visualize detected lanes |
| Lane center line | `cv2.polylines` | Draw interpolated center path |

## Requirements

- Python 3.x
- OpenCV (`cv2`)
- NumPy

```bash
pip install opencv-python numpy
```

## References

- [Building a Lane Detection System – Analytics Vidhya](https://medium.com/analytics-vidhya/building-a-lane-detection-system-f7a727c6694)
- [Find and Draw Contours Using OpenCV – GeeksforGeeks](https://www.geeksforgeeks.org/find-and-draw-contours-using-opencv-python/)

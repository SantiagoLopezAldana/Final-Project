## Implementation

\<div align="center">

**DE10-Lite FPGA · Intel MAX 10 · ESP32 · Python**

\</div>

The system was implemented using a DE10-Lite FPGA, with an ESP32 acting as a UART communication bridge between the FPGA and a Python application.

\<div align="center">   \<strong>Python → ESP32 → FPGA → ESP32 → Python\</strong> \</div>

The implementation consists of the following stages:

1. **Image transmission:** Python resizes the input image to 128 × 128 pixels and transmits its RGB data (49,152 bytes) through UART at 115200 baud.
2. **Grayscale conversion:** The FPGA converts each RGB pixel into grayscale using (Gray=(R+2G+B)/4).
3. **Thresholding:** Pixel intensities are compared against a threshold of 128 to generate a binary image.
4. **Contouring:** A local 2 × 2 neighborhood condition is applied to filter active pixels.
5. **Feature extraction:** The FPGA calculates the object's area, perimeter, bounding-box dimensions, and centroid coordinates.
6. **Classification:** Extracted features are compared against predefined reference ranges to determine whether the object corresponds to a Cali bean.

Finally, the FPGA transmits the resulting binary image (16,384 bytes) and a classification byte (`is_bean`) back to Python for visualization.



<h2 align="center">Implementation</h2>

<p align="center">
  <strong>DE10-Lite FPGA · Intel MAX 10 · ESP32 · Python</strong>
</p>

<p align="center">
  The system uses a DE10-Lite FPGA, with an ESP32 acting as a UART
  communication bridge between the FPGA and a Python application.
</p>

<h3 align="center">System Workflow</h3>

<p align="center">
  <strong>Python → ESP32 → FPGA → ESP32 → Python</strong>
</p>

<h3>Processing Pipeline</h3>

<ol>
  <li>
    <strong>Image Transmission:</strong>
    Python resizes the input image to 128 × 128 pixels and transmits
    its RGB data (49,152 bytes) through UART at 115200 baud.
  </li>
  <li>
    <strong>Grayscale Conversion:</strong>
    The FPGA converts each RGB pixel into grayscale using
    <code>Gray = (R + 2G + B) / 4</code>.
  </li>
  <li>
    <strong>Thresholding:</strong>
    Pixel intensities are compared against a threshold of 128
    to generate a binary image.
  </li>
  <li>
    <strong>Contouring:</strong>
    A local 2 × 2 neighborhood condition is applied to filter
    active pixels.
  </li>
  <li>
    <strong>Feature Extraction:</strong>
    The FPGA calculates the object's area, perimeter,
    bounding-box dimensions, and centroid coordinates.
  </li>
  <li>
    <strong>Classification:</strong>
    Extracted features are compared against predefined reference
    ranges to determine whether the object corresponds to a Cali bean.
  </li>
</ol>

<p>
  Finally, the FPGA transmits the resulting binary image
  (16,384 bytes) and a classification byte
  (<code>is_bean</code>) back to Python for visualization.
</p>

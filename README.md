# Image Scaling C++ Implementations

This repository is a collection of C++ source files demonstrating various image scaling and interpolation algorithms. The implementations are provided as separate, self-contained examples. Some examples use the OpenCV library for image loading and manipulation, while others operate directly on BMP image files with raw C++ and Windows headers.

This project was created in Visual Studio, and a solution file (`ImageScalling.sln`) is provided.

## Source File Descriptions

The primary examples in this repository are:

*   **`Source.cpp`**: An OpenCV-based example that first downscales an image by 50% and then enlarges it using a Catmull-Rom interpolation filter.
*   **`bicubic.cpp`**: A self-contained utility that does **not** require OpenCV. It reads a 24-bit Windows BMP file (`.bmp`) and resizes it using one of three selectable algorithms: Nearest Neighbor, Bilinear, or Bicubic interpolation.
*   **`Catmull-rom-Image.cpp`**: An OpenCV-based example that demonstrates upsampling an image using Catmull-Rom spline interpolation. Unlike `Source.cpp`, it does not downsample the image first. It also includes a PSNR (Peak Signal-to-Noise Ratio) calculation.
*   **Other Files**: The repository contains other `.cpp` files (`Img_Interpolation_CMR_OK.cpp`, `NV_CTMR_ZOOM.cpp`, etc.) which are variations and tests of these core concepts.

## Dependencies

*   **Visual Studio**: The project is structured as a Visual Studio solution.
*   **OpenCV 4.2**: The examples that use OpenCV (`Source.cpp`, `Catmull-rom-Image.cpp`, etc.) are configured to use OpenCV 4.2 via a NuGet package (`packages.config`). Visual Studio should handle the restoration of this package automatically.
*   **C++ Compiler**: A standard C++ compiler is required.

## Building the Project

1.  Clone the repository.
2.  Open the `ImageScalling.sln` file in Visual Studio.
3.  Visual Studio should automatically restore the `opencv4.2` NuGet package. If not, right-click the solution in the Solution Explorer and select "Restore NuGet Packages".
4.  Build the solution (e.g., by pressing `F7` or `Ctrl+Shift+B`).

## Running the Examples

**IMPORTANT:** The source files in this project are not configured to run out-of-the-box. Each file is a separate `main` program and contains **hardcoded local file paths**.

To run a specific example, you must:

1.  **Set the Startup Item**: In Visual Studio's Solution Explorer, right-click the desired `.cpp` file (e.g., `Source.cpp`) and select "Set as Startup Item".
2.  **Edit the Source Code**: Open the file and change the hardcoded image path to a valid path on your local machine.

    *   For example, in `Source.cpp`, you must change this line:
        ```cpp
        IplImage* img = cvLoadImage("E:\\these_doctorat_2014\\DVD_publication\\Papier-Fakhri-salim\\Images\\image2\\image2.jpg");
        ```
    *   In `bicubic.cpp`, the code is hardcoded to load `img1.bmp` from the same directory. You will need to place an image with that name there or change the path in the code.

3.  Run the project from Visual Studio (e.g., by pressing `F5`).

## Implemented Algorithms

This code collection includes implementations or demonstrations of the following interpolation algorithms:

*   **Nearest Neighbor**
*   **Bilinear Interpolation**
*   **Bicubic Interpolation**
*   **Catmull-Rom Spline Interpolation**

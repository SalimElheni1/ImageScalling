# ImageScalling

Image upscaling experiments in C++ from my computer-vision research years: Catmull-Rom spline interpolation compared with bicubic interpolation, with PSNR and SSIM quality metrics.

## What's inside

| File | Purpose |
| --- | --- |
| `Catmull-rom-Image.cpp`, `CMR.h`, `Img_Interpolation_CMR_OK.cpp`, `interpolation.cpp`, `NV_CTMR_ZOOM.cpp` | Catmull-Rom spline interpolation for image zoom |
| `bicubic.cpp` | Bicubic and bilinear interpolation for comparison |
| `quality_metrics.h` | PSNR and SSIM to compare results against the original |
| `decime.png`, `dest.png` | Sample input (decimated) and output images |

## Build

Visual Studio solution (`ImageScalling.sln`) using the OpenCV 4.2 NuGet package. Open the solution, restore NuGet packages, then build and run.

## Author

**Salim Elhani** · [GitHub](https://github.com/SalimElheni1) · [LinkedIn](https://www.linkedin.com/in/salimelheni1/)

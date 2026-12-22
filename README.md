# Hardware Pattern Detection in Verilog

**Find and count a pattern in an image using convolution, max pooling and thresholding, written in Verilog.**

This project shows how the basic operations behind convolutional neural networks can be built as hardware. It takes a 4-bit image and a test pattern, then counts how many times the pattern appears. There are versions for 128x128 and 256x256 images.

> The filters are fixed, not learned. This is a CNN-style detection pipeline, not a trained neural network.

## Highlights

- **Verilog implementation** of convolution and max pooling stages
- **Two image sizes:** 128x128 and 256x256
- **4-bit pixels** to keep data widths small
- **Pipelined convolution** stages
- **Sort-free thresholding** using direct comparison

## Pipeline

```mermaid
flowchart LR
    A[Input image] --> C[Laplacian filter]
    B[Test pattern] --> D[Laplacian filter]
    C --> E[Image and pattern convolution]
    D --> E
    E --> F[2x2 max pooling]
    F --> G[Threshold and count]
```

1. **Feature extraction:** a Laplacian filter highlights edges in both the image and the pattern.
2. **Matching:** the two feature maps are convolved. Strong responses suggest a match.
3. **Pooling:** max pooling halves each spatial dimension.
4. **Detection:** responses are compared with a threshold and counted.

## Choosing the threshold

The threshold depends on image size. For the same pattern, a 256x256 image needs a higher threshold than a 128x128 image.

## Repository layout

| Folder | Contents |
| --- | --- |
| `CNN_128x128/` | Design for 128x128 images |
| `CNN_256x256/` | Design for 256x256 images |
| `Convolution Stage 1/` | Laplacian filter convolution |
| `Convolution Stage 2/` | Image and pattern convolution |
| `Max Pooling Layer/` | Max pooling |
| `Image_to_Binary_MATLAB/` | Image conversion in MATLAB |
| `Test Files_128/`, `Test Files_256/` | Test inputs |
| `Outputs/` | Simulation outputs |

## Why it matters

Much of today's AI runs on specialised hardware built to do convolutions and matrix arithmetic quickly and with less energy. This project is a small, readable example of that idea.

- **Learning:** students can follow how convolution and pooling work as circuits, not just as library calls.
- **Edge computing:** the same building blocks matter for devices that process images locally, where power and memory are limited.
- **Experimentation:** it is a starting point for trying other filters, bit widths and pipeline designs.


## Contributing

Bug reports and pull requests are welcome. Useful areas: self-checking testbenches, a parameterized image size and support for open-source simulators.

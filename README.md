# AI Image-to-Video Generation (Stable Diffusion + Video Diffusion)

## Overview
This project demonstrates an end-to-end **AI image-to-video generation pipeline** using state-of-the-art diffusion models.  
The workflow focuses on **high-quality visuals**, **identity preservation**, and **practical production constraints**.

The pipeline includes:
- Text-to-Image generation using **Stable Diffusion XL (SDXL)** via **ComfyUI**
- Image-to-Video generation using **Stable Video Diffusion (Img2Vid)**
- Post-processing by generating and stitching short video clips


## Workflow

1. Generated a high-quality base image using **ComfyUI (SDXL – Juggernaut XL)**
2. Used the generated image as input for **Stable Video Diffusion (Image-to-Video)**
3. Generated multiple **short motion clips (4 seconds each)**
4. Combined clips to form a longer, consistent video output


## Why Short Clips Instead of One Long Video?

Image-to-video diffusion models perform best on **short temporal sequences**.  
Generating long videos in a single pass often leads to:

- Identity drift (face changes over time)
- Temporal artifacts
- Loss of sharpness and realism

By generating **multiple short clips**:
- Facial identity remains consistent
- Motion quality is higher
- Clips can be safely stitched in post-processing
 **real-world production best practices**.



## Tools & Models Used

### Image Generation
- **ComfyUI**
- **Stable Diffusion XL (SDXL)**
- **Juggernaut XL checkpoint**

### Video Generation
- **Stable Video Diffusion (Img2Vid)**
- **Hugging Face Spaces (Community Demo)**

### Post-Processing
- Manual clip review
- Optional stitching using video editing tools or ffmpeg


## Results

- Generated **4 short video clips**
- Each clip duration: **~4 seconds**
- Maintained strong facial identity consistency
- Used different motion seeds to introduce natural variation
- Total effective video duration can be extended by stitching clips


## Limitations & Future Improvements

### Current Limitations
- Free Hugging Face Spaces limit video duration (~4 seconds per clip)
- GPU and quota restrictions prevent longer single-pass videos

### Future Improvements
- Local GPU-based video generation
- Automated clip stitching pipeline
- Transition blending between clips
- Prompt-based motion control


## Project Structure

```text
ai-image-to-video/
├── images/
│   └── base_image.png
├── videos/
│   ├── clip_1.mp4
│   ├── clip_2.mp4
│   ├── clip_3.mp4
│   └── clip_4.mp4
├── screenshots/
│   └── comfyui_workflow.png
└── README.md


Finalize AI image-to-video pipeline documentation

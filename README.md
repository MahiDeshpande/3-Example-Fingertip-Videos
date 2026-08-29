# Fingertip Video Datasets for Computer Vision PPG Module

This repository serves as the media directory for a **Georgia Tech CEISMC** outreach learning module. 

The module introduces students to **Computer Vision** and **Photoplethysmography (PPG)** processing using Python. By performing signal analysis on fingertip video recordings captured with a camera flash, students extract blood volume changes to calculate real-time heart rates (BPM).

---

## 📹 Video File Breakdown

The directory contains five sample MP4 video assets used across testing, unit validation, and module execution:

| File Name | Description | Primary Use Case |
| :--- | :--- | :--- |
| `finger_vid_test.mp4` | Short recording clip. | **Pipeline Test:** Used to verify GitHub raw URL fetching and `!wget` imports into Google Colab environments. |
| `fingertip_video_real_life.mp4` | Real-world fingertip recording under baseline conditions. | **Accuracy Testing:** Sample data for testing noise handling and signal processing algorithms. |
| `fingertip_video_real_life_gold_standard.mov` | High-quality controlled fingertip recording. | **Comparative Analysis:** Serves as a benchmark real-life sample with minimal motion artifacts. |
| `fingertip_video_simulation.mp4` | Synthetically generated video with a mathematically modeled pulse wave. | **Proof of Concept / Unit Test:** Generates a clean sine wave baseline to verify students' FFT logic without biological variables. |
| `video.mp4` | Fingertip recording captured by **Assistant Professor Dr. Sara Fridovich-Keil**. | **Module Reference Example:** The primary reference video used in the workshop, demonstrating optimal lighting and pressure conditions. |

---

## 🛠 Usage in Google Colab

These assets are downloaded directly into Jupyter / Google Colab notebooks via the GitHub Raw link:

```python
!wget "[https://raw.githubusercontent.com/Mahi-Mischief/3-Example-Fingertip-Videos/main/video.mp4](https://raw.githubusercontent.com/Mahi-Mischief/3-Example-Fingertip-Videos/main/video.mp4)" -O finger_video.mp4

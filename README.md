# Low-Light Enhancement and Object Detection

Research project for my MSc thesis at Nanjing Normal University.

**Question:** Does learned low-light image enhancement (Zero-DCE++) improve a modern object detector (YOLOv8n) on real low-light images (ExDark), and what happens when the image representation differs between training and testing?

**Approach (summary)**
- Controlled comparison of raw vs enhanced images at training and test time
- Multiple training seeds
- Pre-specified analysis of image changes caused by enhancement
- Latency measurement of the full enhancement + detection pipeline

**Status:** Manuscript in preparation. Code, configurations and results will be released here after publication.

**Data:** This project uses the public [ExDark dataset](https://github.com/cs-chan/Exclusively-Dark-Image-Dataset). No dataset images are redistributed in this repository.

**Contact:** Afaq Ahmad, afaqahmad0877@gmail.com

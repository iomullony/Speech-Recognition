# Speech Recognition

This report documents the design, implementation, and evaluation of a spoken word classifier developed as part of the Speech Recognition Lab. The objective is to train models capable of correctly identifying spoken commands from audio recordings.

The dataset used is the *Speech Commands Dataset* by Warden (2018), which comprises thousands of one-second WAV recordings spanning 30 distinct spoken words (e.g., "yes", "no", "up", "down"). The classification task targets a subset of ten directional and control commands: *up, down, left, right, yes, no, on, off, stop,* and *go*.

The pipeline consists of three main stages: (1) audio preprocessing and feature extraction, (2) training and systematic comparison of four classifiers, and (3) recording and classifying five personal voice samples. All code is implemented in Python using the `librosa` and `scikit-learn` libraries.

**NOTICE:** Remeber to download the *Speech Commands Dataset* before running this code. The folder should be called `speech_commands`

Also the final work is in [version 2]("midterm1_v2.ipynb")
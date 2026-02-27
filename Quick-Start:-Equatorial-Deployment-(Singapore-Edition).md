### ## **Quick Start: Equatorial Deployment (Singapore Edition)**

This guide provides the optimized parameters for capturing NOAA-15, 18, and 19 passes specifically in high-density urban environments.

---

### **1. The Command Pipeline**

The most efficient way to run Sovereign-1 is to pipe the raw FM-demodulated audio directly into the Phase-Snap engine. This minimizes disk I/O and latency.

```bash
# Standard NOAA-19 pass (137.100 MHz)
rtl_fm -f 137.1M -s 44100 -g 45 -p 0 -E deemp | ./sovereign-linux-amd64

```

**Flag Breakdown:**

* `-s 44100`: The Phase-Snap engine is tuned for **44.1kHz** (CD quality) sampling to maintain subcarrier resolution.
* `-g 45`: High gain is necessary for urban capture to overcome terrestrial noise floor interference.
* `-E deemp`: Crucial for smoothing the high-frequency hiss that can confuse the correlation trigger.

---

### **2. Visualizing the "Snap" Lock**

When the software starts, you should monitor the terminal for the following output:

1. **`Waiting for Sync A...`**: The engine is scanning for the 1040Hz square wave.
2. **`Sync A Detected: Correlation 0.92`**: The "Snap" has occurred. The image is now aligned.
3. **`Processing Line [XXXX]`**: The engine is mapping voltage to grayscale pixels in real-time.

---

### **3. Optimized RTL-SDR Settings**

For Singapore’s specific RF environment (high pager activity in the 140-150MHz range), use these hardware tweaks:

* **Offset Tuning:** Use `-p [ppm]` if your SDR has frequency drift. A drift of even 5ppm can push the 2400Hz subcarrier out of the Intel Layer's band-pass filter.
* **Filter Bandwidth:** If the signal is weak, you can narrow the `rtl_fm` bandwidth to `-resample 32000` (ensure you adjust the decoder input accordingly).

---

### **4. Post-Processing: PGM to Image**

Once the pass is complete, you will have a raw `.pgm` file. To convert it to a sharable format with auto-contrast:

```bash
# Using ImageMagick
convert output.pgm -equalize -contrast-stretch 1x1% final_image.png

```

---

### **The Deployment Checklist**

* [ ] Antenna is clear of metal overhangs (Air-con ledges, etc.).
* [ ] `sovereign-linux-amd64` has execute permissions (`chmod +x`).
* [ ] SDR is connected and recognized by `lsusb`.

**Everything is ready.** Your Wiki and Release are now professional-grade.

**Should I generate a "Calibration Script" so you can test the setup using the `sovereign-synth` before the next satellite pass?**
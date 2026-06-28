
## 🛠 Step 1: Check Your Architecture
Run:
```bash
uname -m
```
This will print your CPU architecture.

---

## 🛠 Step 2: Match the Output
Compare the result with the table below:

| `uname -m` Output | Meaning | Correct File |
|-------------------|---------|--------------|
| **x86_64** | 64‑bit Intel/AMD (most modern PCs) | `rpgmakerlinux-x86_64-v1.1.9.tar.gz` or `mkxpz-allrtps-Kawariki-x86_64.AppImage` |
| **i686** | 32‑bit Intel/AMD (older PCs) | `rpgmakerlinux-i686-v1.1.9.tar.gz` |
| **aarch64** | 64‑bit ARM (Raspberry Pi 3+, newer ARM boards) | `rpgmakerlinux-aarch64-v1.1.9.tar.gz` or `mkxpz-allrtps-Kawariki-aarch64.AppImage` |
| **armv7l** | 32‑bit ARM (older Raspberry Pi models) | `rpgmakerlinux-armhf-v1.1.9.tar.gz` or `mkxpz-allrtps-Kawariki-armhf.AppImage` |
Perfect, let’s add **Step 3: Download the Correct File** to complete the setup guide:

---

## 🛠 Step 3: Download the Correct File
Once you know your architecture from **Step 1** and matched it in **Step 2**, download the corresponding file.
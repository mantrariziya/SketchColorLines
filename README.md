# MantOS Sketch ColorLines

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![NumPy](https://img.shields.io/badge/NumPy-Matrix-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pillow](https://img.shields.io/badge/Pillow-Imaging-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

An RGB vector line-art visualizer built with Python, Tkinter, Pillow, NumPy, and Turtle Graphics that renders photos using horizontal colored strokes.

![MantOS Sketch ColorLines Preview](screenshots/preview.png)

---

## Why This Project?

Transforms raster photographs into stylized scanline vector art driven by real per-pixel RGB values.

* Samples pixel color arrays via Pillow + NumPy and animates colored line strokes on a Turtle Graphics screen.
* Useful for creative coding visuals and raster-scanline demonstrations.

---

## Features

| Feature | Description | Status |
|---|---|---|
| RGB Scanline Plotting | Reads RGB color channels across each row and plots corresponding colored pen strokes. | Complete |
| Live Turtle Animation | Renders real-time multi-color stroke passes on screen. | Complete |
| Responsive Dark Slate UI | File chooser, High-DPI window/taskbar icon, and built-in Help window. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI & Canvas | Python `tkinter` & `turtle` | Image loader and Turtle line-drawing engine |
| Image Matrix | `Pillow` & `NumPy` | RGB matrix sampling and downscaling |

---

## Project Structure

```text
MantOS Sketch ColorLines/
├── MantOS_Sketch_ColorLines.py            # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - Sketch ColorLines Setup.exe # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/SketchColorLines.git
   cd SketchColorLines
   ```
2. Install required Python packages:
   ```bash
   pip install pillow numpy
   ```
3. Run the application:
   ```bash
   python MantOS_Sketch_ColorLines.py
   ```
4. Optional (Windows): Install via `MantOS - Sketch ColorLines Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

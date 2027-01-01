<p align="center">
  <img src="https://raw.githubusercontent.com/PRISM-GUI/PRISM/main/doc/logo/logo.png" alt="PRISM" width="420"/>
</p>

<h3 align="center">Write a struct, get a UI. On a desktop, in a browser, on a board.</h3>

<p align="center">
  <a href="https://prism-gui.github.io/PRISM/">Try it in your browser</a> ·
  <a href="https://prism-gui.readthedocs.io/en/latest/">Read PRISM's manual</a> ·
  <a href="https://github.com/PRISM-GUI/candide/releases">Download Candide</a> ·
  <a href="https://candide.readthedocs.io">Read Candide's manual</a>
</p>

**[PRISM](https://github.com/PRISM-GUI/PRISM)** is a GUI framework written from scratch in C++26, with a Python package. It draws on
a thread of its own, so slow code never freezes the window.

<p align="center">
  <img src="https://raw.githubusercontent.com/PRISM-GUI/PRISM/main/doc/screenshots/struct_to_ui.svg" alt="A C++ struct on the left, the window PRISM makes from it on the right" width="760"/>
</p>

**[Candide](https://github.com/PRISM-GUI/candide)** is an IDE built on it, for Python, C++ and more. AI agents work beside you, and you keep or drop
each of their changes.

<p align="center">
  <img src="https://raw.githubusercontent.com/PRISM-GUI/candide/main/docs/pictures/review.png" alt="Candide: an agent's change under review, with Keep and Drop above each part" width="760"/>
</p>

| | |
|---|---|
| [PRISM](https://github.com/PRISM-GUI/PRISM) | the framework: C++, and Python with `pip install prism-gui` |
| [Candide](https://github.com/PRISM-GUI/candide) | the IDE: an app for Linux, macOS and Windows, or `pip install candide` |
| [ycpp](https://github.com/PRISM-GUI/ycpp) | shared documents: a Yjs-compatible CRDT library in C++23, for desktops and microcontrollers |
| [prism-esp32](https://github.com/PRISM-GUI/prism-esp32) | PRISM on the ESP32-S31-Korvo-1, with images ready to flash |
| [prism-stm32](https://github.com/PRISM-GUI/prism-stm32) | PRISM on the STM32H7B3I-DK and the STM32F746G-DISCO |
| [prism-mp3-player](https://github.com/PRISM-GUI/prism-mp3-player) | an MP3 player with a click wheel, for the desktop and the ESP32 board |

All of it is young: PRISM is a research project, and Candide is early but used every day to write both.

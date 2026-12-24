# Enmanuel D. Becerra C.
**Systems Architect | Performance Engineer | Electrical Engineer**

I am an Electrical Engineer transitioned into High-Performance Software Architecture. My work focuses on **Silicon-Logic Parity** — the idea that software should respect the physical limits of the hardware it runs on.

Through the **Nodepp Project**, I have demonstrated that we can achieve **11,000x Virtual Memory efficiency** and **13x Infrastructure ROI** by moving away from heavy managed runtimes toward deterministic, vertically integrated C++ architectures.

- **Technical Writing:** [EDBCBlog on Medium](https://medium.com/@EDBCBlog)
- **Lead Dev:** [The Nodepp Project](https://github.com/NodeppOfficial) — High-performance Async C++.
- **Performance:** My frameworks hit **10K+ RPS** (Requests per Second) in a low-power dual-core hardware through SSO and Zero-Copy optimizations.

## Selected Research & Publications
- [Green Computing at the Edge: Scaling Resource-Dense Applications through Deterministic RAII and Silicon-Logic Parity.](https://nodeppofficial.github.io/nodepp-doc/whitepaper)
- [Mastering APIfy: A Routing Protocol for Structured C++ Messaging](https://medium.com/@EDBCBlog/mastering-apify-a-routing-protocol-for-structured-c-messaging-400ac5e023d6)
- [Surviving the Shadows: Building an Unbreakable Server on the Dark Web](https://medium.com/@EDBCBlog/surviving-the-shadows-building-an-unbreakable-server-on-the-dark-web-4cd59515b9ab)

## Core Stack & Expertise

| Category | Technologies |
| --- | --- |
| **Low-Level I/O** | `io_uring`, `epoll`, `kqueue`, `IOCP`, Linux/Windows Kernel Primitives |
| **Memory Systems** | Deterministic RAII, Zero-Copy Slicing, Cache-Locality Optimization |
| **Concurrency** | Stackless Coroutines, Actor-Reactor Models, Async Event-Loops |
| **Platforms** | Bare-Metal (ESP32/AVR), Linux Servers, WASM, Windows |

## Hardware & Systems Engineering

### [SAP-1 Computer](https://github.com/EDBCREPO/SAP-1)
A functional implementation of the **Simple-As-Possible (SAP-1)** computer architecture from Albert Paul Malvino’s *Digital Computer Electronics*. This project represents my deep understanding of instruction sets, bus architectures, and CPU logic.

### [TensorML-Arduino](https://github.com/EDBCREPO/TensorML-Arduino)
A "from-scratch" Image Processing and Machine Learning library for the ESP32 and OV7670. 
- **Custom Tensor Engine:** Pointer-arithmetic math operators and manual memory management designed for the constraints of embedded systems.
- **Embedded Vision:** Real-time implementation of Haar Cascades, Sobel filters, LBP, and template matching.
- **Neural Framework:** Built-in MLP (Multi-Layer Perceptron) featuring manual backpropagation and custom activation kernels (ReLU, Sigmoid, Softmax).

## Lead Research: The Nodepp Project
**[Nodepp](https://github.com/NodeppOfficial/nodepp)** is my research into the **Efficiency Paradox**. It is a unified asynchronous C++ runtime that scales from 8-bit microcontrollers to multi-core cloud servers with one codebase.

- **Performance:** 2.9MB RSS @ 6,000+ RPS (Outperforming Go and Bun in the same machine).
- **Innovation:** Architected `ptr_t` (Deterministic Memory), `kernel_t` (Unified Reactor) and `coroutine_t` (stackless coroutine).
- **Impact:** Built for Green Computing — reducing data center energy consumption through instruction-per-watt efficiency.

## Featured Projects & Experiments

| Project | Description |
| :--- | :--- |
| **[Clustor](https://github.com/EDBCREPO/clustor)** | A high-availability Tor Hidden Service load balancer built with Nodepp. |
| **[Termia](https://github.com/EDBCREPO/termia)** | An asynchronous terminal-based AI assistant optimized for low-latency interaction. |
| **[Stable Diffusion Raylib](https://github.com/EDBCREPO/Raylib-Stable-Diffusion)** | AI image generation integrated directly with Raylib. |
| **[Arduino Enigma](https://wokwi.com/projects/449104127751150593)** | Asynchronous Enigma Machine simulation running on an Arduino Nano (2KB RAM). |
| **[Duck Hunt VR](https://edbcrepo.itch.io/duck-hunt-vr)** | High-performance WASM port featuring AR marker tracking and low-latency orientation. |
| **[Raylib Gemini Chat](https://github.com/EDBCREPO/raylib-gemini-chat)** | Real-time LLM integration within a native C++ rendering engine. |
| **[SpaceSus.io](https://ungine-dev.github.io/SpaceSus.io/)** | Fullstack P2P multiplayer game built on Nodepp, WebRTC, and Raylib. |
| **[Ungine](https://github.com/Ungine-Dev/nodepp-ungine)** | Open-source game engine designed to simplify game development across 2D, 3D, and Virtual Reality platforms. |

---

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![GPGPU](https://img.shields.io/badge/GPGPU-NVIDIA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/windows-00599C?style=for-the-badge&logo=windows&logoColor=white)

## Let's talk Engineering

- **Email:** [becerracenmanueld@gmail.com](becerracenmanueld@gmail.com)
- **Ko-fi:** [Support my open-source research](https://ko-fi.com/edbc_repo)
- **Medium:** [Deep-dives into C++ and Hardware Architecture](https://medium.com/@EDBCBlog)

*"Software is just an arrangement of electrons. I make sure they're moving at maximum efficiency."*

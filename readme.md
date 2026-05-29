# 🌌 3D Immersive Workspace Portfolio

<p align="center">
  <img src="./static/images/preview-image.jpg" alt="Portfolio Preview" width="100%" style="border-radius: 8px; border: 1px solid rgba(0, 212, 255, 0.2); box-shadow: 0 0 20px rgba(0, 212, 255, 0.15);"/>
</p>

<p align="center">
  <strong>An interactive 3D developer portfolio and retro OS environment built using Three.js, Webpack, and TypeScript.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-%23000000.svg?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js"/>
  <img src="https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Webpack-%238DD6F9.svg?style=for-the-badge&logo=webpack&logoColor=black" alt="Webpack"/>
  <img src="https://img.shields.io/badge/Express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" alt="Express.js"/>
  <img src="https://img.shields.io/badge/Node.js-%23339933.svg?style=for-the-badge&logo=node.do-js&logoColor=white" alt="Node.js"/>
</p>

---

## ✨ Features

- 🎥 **Cinematic 3D Scene**: A high-fidelity, interactive 3D office workspace environment.
- 🖥️ **Integrated OS Monitor**: The virtual computer screen is fully interactive, rendering a live responsive OS portfolio via iframe.
- 🔄 **Event Propagation**: Mouse events (movement, clicks, drag) and keyboard inputs inside the 3D viewport propagate smoothly into the 2D iframe.
- 🎨 **4K Baked Textures**: High-resolution pre-rendered lighting maps (`baked_computer.jpg`, `baked_decor_modified.jpg`, `baked_environment.jpg`) for maximum performance and visual excellence.
- 🎵 **Atmospheric Audio**: Vintage computer start-up chimes, mechanical keyboard keystrokes, mouse click click sounds, and ambient office hum.

---

## 🚀 Tech Stack

- **Core Renderer**: Three.js (WebGL + CSS3DRenderer)
- **Programming Language**: TypeScript
- **Bundler & Dev Server**: Webpack 5 + Webpack Dev Server
- **Styling**: Modern CSS3 (Neon gradients, glassmorphism, scanlines)
- **Backend (Optional)**: Node.js, Express.js, Nodemailer (for contact forms)

---

## 📂 Project Structure

```text
heffernan-base/
├── bundler/            # Webpack configuration files (dev, prod, common)
├── server/             # Express.js backend server (mail API & static server)
├── src/
│   ├── Application/    # Modular Core Application Logic
│   │   ├── Camera/     # Orbit controls, keyframe transitions, zoom
│   │   ├── World/      # 3D meshes (Computer, Decor, MonitorScreen, Environment)
│   │   ├── UI/         # Overlays, Loading & BIOS startup screens
│   │   └── Utils/      # Sizes, Time, Resources loader, Debug GUI
│   ├── Shaders/        # GLSL shaders (coffee steam, screen dimming)
│   ├── script.ts       # Application entrypoint
│   └── style.css       # Global styles
├── static/             # Static Assets (3D models, textures, audio, images)
│   ├── models/         # GLTF models & baked JPEG textures
│   └── monitor-os/     # Local HTML fallback loaded inside the computer monitor
```

---

## 🛠️ Installation & Setup

Make sure you have [Node.js](https://nodejs.org/) installed.

### 1. Clone & Install Dependencies
```bash
# Clone the repository
git clone https://github.com/souldew8/3d-folio.git
cd 3d-folio

# Install npm packages
npm install
```

### 2. Run the Development Server
```bash
# Start local dev server at http://localhost:8080
npm run dev
```

### 3. Build & Run for Production
```bash
# Compile and optimize assets into /public
npm run build

# Start the Express server
npm start
```

---

## ⚙️ Customization Guide

### Changing the Monitor Screen
To change the website displayed inside the virtual computer monitor, update the `iframe.src` in [MonitorScreen.ts](file:///d:/new%20portfolio/heffernan-base/src/Application/World/MonitorScreen.ts):
```typescript
iframe.src = 'https://your-custom-website.com/';
```

### Modifying the 3D Textures
To edit the colors or theme of the desk, walls, or computer casing:
- **Computer & Keyboard:** [baked_computer.jpg](file:///d:/new%20portfolio/heffernan-base/static/models/Computer/baked_computer.jpg)
- **Decor & Desk:** [baked_decor_modified.jpg](file:///d:/new%20portfolio/heffernan-base/static/models/Decor/baked_decor_modified.jpg)
- **Room Walls & Floor:** [baked_environment.jpg](file:///d:/new%20portfolio/heffernan-base/static/models/World/baked_environment.jpg)

*Open these files in Photoshop or Figma to adjust Hue/Saturation, color balance, or overlay custom branding.*

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE.md](file:///d:/new%20portfolio/heffernan-base/LICENSE.md) for details.

---
<p align="center">Made with ❤️ by <a href="https://webdevmanish.in/">WebDevManish</a></p>

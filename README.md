# Recon4G 3D splat engine

This page holds the free **3D splat engine** that the Recon4G desktop app downloads when a user presses
**Install the 3D splat engine** (Drone Map & 3D, step 6).

- The engine is **OpenSplat** by Piero Toffanin and contributors (https://github.com/WebODM/OpenSplat), licensed under the
  **GNU Affero General Public License 3.0** (see `LICENSE`).
- It is built **unmodified** from its tagged source by `.github/workflows/build.yml` (the full build recipe), and published
  under **Releases** with the SHA-256 of every file. Recon4G checks the SHA-256 before it installs anything.
- Two packages: `cpu` for any Windows PC (slow) and `nvidia` for computers with an NVIDIA graphics card (fast).
- The engine is a separate program. Recon4G runs it on the user's own computer and does not include it.

Source code of the engine: https://github.com/WebODM/OpenSplat/tree/v1.2.2 (commit 62fd86fe3b62644b65890557ad9bf397abdc7cfb).
The packages also contain libtorch (PyTorch, BSD-style license) and OpenCV 4.9.0 (Apache License 2.0), unmodified.

## AI helper (ForgeMotion)

The same page also holds the **AI helper** that the Recon4G Windows app downloads when a user turns on the AI scene helper
in ForgeMotion. It runs only on the user's own computer; nothing is sent anywhere.

- The engine is the **llama.cpp server** (MIT license, `LICENSE-llama.cpp-MIT.txt` in the package), built unmodified from the
  llama.cpp source inside the llama-cpp-python 0.3.38 source package on PyPI (checked by SHA-256) by `.github/workflows/ai.yml`.
  One package for every Windows PC: processor parts for any CPU, and the Vulkan part for NVIDIA, AMD and Intel graphics cards.
- The model is **Qwen 3.5 9B** by the Qwen team (Apache License 2.0), the Q4_K_M file and its picture reader, unmodified.
  The model file is cut into parts under 2 GB; joined in order they are the original file.
- Published under **Releases** as `ai-1` with the SHA-256 of every file. Recon4G checks the SHA-256 before it uses anything.

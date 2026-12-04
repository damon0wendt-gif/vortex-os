# Vortex OS Linux image

This folder is a separate Bazzite-based edition of Vortex OS. The earlier
freestanding C kernel remains in the parent project; this image uses Bazzite's
Linux kernel, KDE desktop, and hardware-driver stack instead.

## What this provides

- Bazzite KDE as the base gaming system.
- Bazzite's proprietary NVIDIA driver image for supported NVIDIA hardware,
  including the intended RTX 5060 Ti target.
- A bootable installer image built by the official Universal Blue image
  template workflows.

This does not make the freestanding C kernel use Linux drivers. VirtualBox will
usually expose its virtual display adapter rather than the host RTX 5060 Ti.

## First build

1. Create an **empty** GitHub repository named `vortex-os` (do not initialize it
   with a README, license, or `.gitignore`).
2. The image references are configured for
   `ghcr.io/damon0wendt-gif/vortex-os`.
3. Generate a Cosign key pair as described in the
   [official template instructions](https://github.com/ublue-os/image-template#step-2a-creating-a-cosign-key).
   Save the private key as the GitHub Actions secret `SIGNING_SECRET` and add
   the public `cosign.pub` file to this repository. Never commit `cosign.key`.
4. In PowerShell, from this directory, connect and push to your new repository:

   ```powershell
   git remote add origin https://github.com/damon0wendt-gif/vortex-os.git
   git add .
   git commit -m "Create Vortex OS Bazzite image"
   git push -u origin main
   ```

5. The image workflow builds and publishes
   `ghcr.io/<your-username>/vortex-os:latest`.
6. After that workflow succeeds, run **Build disk images** from the Actions
   tab, choosing `amd64`. Download the `anaconda-iso` artifact to test in
   VirtualBox.

Do not install the image over Windows until it has been tested and you have
backed up important files. A VM test checks that it boots, but does not test
direct access to the RTX 5060 Ti.

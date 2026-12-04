# vortex-os

This is the Linux-based Vortex OS project, kept separate from the freestanding
C kernel in the parent folder. It uses Bazzite KDE and its NVIDIA image as the
base, so Linux supplies the graphics driver stack for supported NVIDIA GPUs.

The configured image repository is
[`damon0wendt-gif/vortex-os`](https://github.com/damon0wendt-gif/vortex-os).

## Build

1. Generate a Cosign key pair following the
   [official image-template instructions](https://github.com/ublue-os/image-template#step-2a-creating-a-cosign-key).
2. Save the private key as the GitHub Actions secret `SIGNING_SECRET`. The
   public `cosign.pub` may be committed; never commit or share `cosign.key`.
3. Push the project to the repository. The image workflow builds and publishes
   `ghcr.io/damon0wendt-gif/vortex-os:latest`.
4. After the image build succeeds, run **Build disk images** in GitHub Actions,
   select `amd64`, then download the `anaconda-iso` artifact.

VirtualBox will normally show its virtual graphics adapter, not the host RTX
5060 Ti. Test the installer in a VM first, and do not install it over Windows
without a backup.

# iMY studiO

**Windows 11 x64 iPhone mirroring project.** This repository is being prepared as a GPL-3.0-only derivative build and integration workspace based on [Mirract / iPhoneMirror](https://github.com/RayrenSX/iPhoneMirror).

## Current status

This repository currently contains project setup only. The first Windows CI workflow builds the pinned upstream USB mirroring engine as a baseline. That baseline is **not yet rebranded as iMY studiO**, and a successful CI build is not proof of testing on a physical iPhone.

- Target: Windows 11 x64
- Initial device test target: iPhone 14 Plus over Lightning USB
- Graphics: use supported hardware acceleration when available; retain a software/CPU path where upstream supports it
- Compatibility: older GPUs and CPU-only PCs must be tested; performance depends on CPU, drivers, resolution and frame rate
- OBS: validate clean preview/window capture after USB mirroring works
- No cloud relay is intended for the local USB mirroring path

## Build baseline

The GitHub Actions workflow checks out the upstream source at a fixed commit, builds on a Windows runner, and publishes the resulting installer as a short-lived Actions artifact. The installer currently retains upstream Mirract product identity and notices until iMY branding and licensing review are completed.

See [UPSTREAM.md](UPSTREAM.md) for provenance and licensing notes.

## License

This project is intended to remain under GPL-3.0-only in accordance with the upstream project. See [LICENSE](LICENSE). Preserve upstream copyright and third-party notices in all redistributed builds.

# Changelog

See also the [releases](https://github.com/eduardoabreu81/anima-reference-forge-neo/releases).

## v0.2.0 - Switched On by the LoRA Tag

- **No panel** - add the method's LoRA to the prompt and the reference picture to **ImageStitch Integrated**, as Forge Neo's Anima Edit works; the tag's weight is the strength and the file tells which method to run
- **Settings → Stable Diffusion → Anima Reference** - Ref Adapter's reference guidance and correction, saved once instead of set every time; they still go into the infotext and come back with PNG Info

## v0.1.0 - First Release

- **Your character in any scene** - put the picture in **ImageStitch Integrated**, write the scene, generate
- **Two methods** - ElectronGirl's **Ref Adapter**, with its own reference guidance, and AnticPan's **Role Ref KV**
- **Turbo checkpoints, Anima 2.9B and Hires. fix** - 8 steps at CFG 1 work, the 2.9B models too, and the second pass reads the reference at its own size

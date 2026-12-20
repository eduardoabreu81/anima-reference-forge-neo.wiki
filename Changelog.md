# Changelog

See also the [releases](https://github.com/eduardoabreu81/anima-reference-forge-neo/releases).

## v0.4.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.4.0 - Anima 2.9B On reForge

- **Anima 2.9B models on reForge** - Ref Adapter and Role Ref KV, trained on 28 blocks, now run on the deeper 2.9B models there too, spread over their blocks with Forge Neo's own block mapping
- **No "not verified" notice on reForge** - reForge lists the extension among its verified third-party scripts, so the "is not verified with third-party scripts" notice it writes on every generation of other families no longer names it
- **Forge Neo unchanged** - the same pictures as v0.3.0, pixel for pixel

## v0.3.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6), which loads Anima on ComfyUI's code; the extension adds only what reForge lacks and changes no reForge file
- **Both methods there** - Ref Adapter and Role Ref KV, switched on by their LoRA tag with the same settings; at CFG 1 the reference guidance runs as 1, as on Forge Neo
- **Reference picture on reForge** - in the extension's own Anima Reference accordion (reForge has no ImageStitch); hires fix gets an exact-size reference too
- **Forge Neo unchanged** - the same pictures as v0.2.0, pixel for pixel

## v0.2.0 - Switched On by the LoRA Tag

- **No panel** - add the method's LoRA to the prompt and the reference picture to **ImageStitch Integrated**, as Forge Neo's Anima Edit works; the tag's weight is the strength and the file tells which method to run
- **Settings → Stable Diffusion → Anima Reference** - Ref Adapter's reference guidance and correction, saved once instead of set every time; they still go into the infotext and come back with PNG Info

## v0.1.0 - First Release

- **Your character in any scene** - put the picture in **ImageStitch Integrated**, write the scene, generate
- **Two methods** - ElectronGirl's **Ref Adapter**, with its own reference guidance, and AnticPan's **Role Ref KV**
- **Turbo checkpoints, Anima 2.9B and Hires. fix** - 8 steps at CFG 1 work, the 2.9B models too, and the second pass reads the reference at its own size

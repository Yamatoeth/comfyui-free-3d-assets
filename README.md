# Free 3D assets with ComfyUI: text or image → textured GLB

Two ComfyUI workflows that turn **a text prompt** or **an image** into a **textured, game-ready 3D model** (`.glb`): about 15,000 triangles, UV-unwrapped, with a 2K PBR texture.

Everything runs locally. Tested on an **RTX 3060 Ti (8 GB VRAM)** with 32 GB of RAM: **about 3.5 minutes** per model.

![Generated image vs textured 3D model](assets/hero.png)

![Turntable of the generated model](assets/turntable.gif)

## What's in this repo

| File | What it is |
|---|---|
| `workflows/text-to-3d.json` | Text prompt → image (Z-Image Turbo) → 3D model |
| `workflows/image-to-3d.json` | Your image → 3D model |
| `input/example_boat.png` | Example image the image workflow opens with |
| `assets/` | Pictures for this README |

The workflows are **plain JSON**. There is no script and nothing to run. The model weights are **not** included: they are downloaded from their official repos (see below).

## The pipeline

```
Text prompt ──► Image (Z-Image Turbo)
                      │
Your image ───────────┤
                      ▼
          Background removal (BiRefNet)
                      ▼
          3D shape (Hunyuan3D 2.1)
                      ▼
   Cleanup: remesh ► decimate ► UV unwrap
                      ▼
       PBR texture painted from 6 views (UltraTex)
                      ▼
                object_final.glb
```

![The workflow in ComfyUI](assets/workflow.png)

## Requirements

- NVIDIA GPU with **8 GB VRAM** or more
- **32 GB RAM** recommended
- **~31 GB** free disk space for the models (~19 GB for the image workflow alone)
- A recent **ComfyUI** (Desktop or portable). All nodes are built in: **no custom nodes**.

## Setup

### Option A: let Claude do it

Open [Claude Code](https://claude.com/claude-code) (desktop app or terminal) and paste this prompt:

```text
Set up a free local pipeline that turns a text prompt or an image into a textured 3D model (.glb) with ComfyUI, on this machine.

1. Check my hardware first: NVIDIA GPU and VRAM, RAM, free disk space on each drive. Tell me if it is below 8 GB VRAM or if no drive has 35 GB free, and stop there.
2. Check whether ComfyUI (Desktop or portable) is installed and recent. If it isn't, tell me to install ComfyUI Desktop from comfy.org and wait for me.
3. Ask me which drive the models should go on. If it isn't ComfyUI's default models folder, add it to ComfyUI's extra model paths config instead of moving ComfyUI.
4. Download these two workflow files into ComfyUI's user/default/workflows folder, and the example image into ComfyUI's input folder:
   https://raw.githubusercontent.com/Yamatoeth/comfyui-free-3d-assets/main/workflows/text-to-3d.json
   https://raw.githubusercontent.com/Yamatoeth/comfyui-free-3d-assets/main/workflows/image-to-3d.json
   https://raw.githubusercontent.com/Yamatoeth/comfyui-free-3d-assets/main/input/example_boat.png
   The workflows are plain JSON. Read them before saving them.
5. Each node that loads a model lists its download link and target folder in properties.models. Download every model listed there, only from huggingface.co/Comfy-Org, into the right folder. Skip files I already have.
6. Confirm every node type in both workflows exists in my ComfyUI (no custom nodes should be needed). Start ComfyUI if needed and queue the text workflow once with its default prompt as a test.
7. When it's done, tell me where the .glb was saved, how long it took, and how to use both workflows.
```

Count about an hour, most of it downloading the models.

### Option B: by hand

1. Install **ComfyUI Desktop** from [comfy.org](https://www.comfy.org/).
2. Download the two files in `workflows/` and drag one into ComfyUI.
3. ComfyUI lists the missing models and offers to download them. Each workflow also has a note, **"Models to download"**, with every direct link and the folder each file goes in.
4. For the image workflow, put `input/example_boat.png` in ComfyUI's `input` folder, or load your own image.

## Models

| File | Folder (`models/…`) | Size | Used by |
|---|---|---|---|
| [z_image_turbo_int8_convrot](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/diffusion_models/z_image_turbo_int8_convrot.safetensors) | `diffusion_models` | 5.8 GB | text only |
| [qwen_3_4b_fp8_mixed](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/text_encoders/qwen_3_4b_fp8_mixed.safetensors) | `text_encoders` | 5.3 GB | text only |
| [ae](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) | `vae` | 0.3 GB | text only |
| [birefnet](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors) | `background_removal` | 0.4 GB | both |
| [hunyuan_3d_v2.1](https://huggingface.co/Comfy-Org/hunyuan3D_2.1_repackaged/resolve/main/hunyuan_3d_v2.1.safetensors) | `checkpoints` | 6.9 GB | both |
| [flux-2-klein-base-9b_int8_convrot](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/diffusion_models/flux-2-klein-base-9b_int8_convrot.safetensors) | `diffusion_models` | 8.8 GB | both |
| [flux-2-klein-9b_empty_prompt](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/embeddings/flux-2-klein-9b_empty_prompt.safetensors) | `embeddings` | 0.02 GB | both |
| [flux-2-klein-9b_distill_lora_avg_rank_345_bf16](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors) | `loras` | 1.8 GB | both |
| [ultratex_flux2_klein_9b_albedo_lora_bf16](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors) | `loras` | 0.45 GB | both |
| [ultratex_flux2_klein_9b_metallic_roughness_lora_bf16](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors) | `loras` | 0.45 GB | both |
| [ultratex_flux2_vae_fp32](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/vae/ultratex_flux2_vae_fp32.safetensors) | `vae` | 0.3 GB | both |

**More than 8 GB of VRAM?** Swap the int8/fp8 files for the bf16 versions in the same repos (`z_image_turbo_bf16`, `qwen_3_4b`, `flux-2-klein-base-9b_bf16`), raise Hunyuan3D's `octree_resolution` to 384, the texture resolution to 4096, and the triangle count.

## How to use

- **Text workflow:** type your object in English in the orange **"Describe your object"** node, then **Run**. Describe the object, not a scene: *"a medieval wooden treasure chest with iron bands"*.
- **Image workflow:** load your image in **"Your image"**, then **Run**. One whole object, well lit, plain background.
- Results go to `ComfyUI/output/3d/`: `object_final_*.glb` (textured model), `object_shape_*.glb` (shape only), `object_ref_*.png` (reference image), `object_albedo_*.png` (texture).
- The orange **"Triangle count"** node sets the polygon budget: 5,000 to 20,000 for game props.
- Always check the reference image: anything in it (a stand, a shadow, a second object) ends up in the model.

## Limitations

- Fine details (small text, ropes, portholes) come out soft.
- The back and bottom are guessed from a single image.
- One object at a time, not a scene.
- Static props: characters need retopology and rigging before animation.

## Licenses: read before you ship anything

The workflow files in this repo are free to use. **The models they download have their own licenses:**

| Model | Role | License |
|---|---|---|
| Z-Image Turbo | Reference image | Apache 2.0 |
| BiRefNet | Background removal | MIT |
| Hunyuan3D 2.1 | 3D shape | Tencent Hunyuan Community License, with **territory restrictions**: check whether it applies where you live |
| UltraTex (FLUX.2 Klein 9B) | Texture | **FLUX Non-Commercial License** |

As it stands, this pipeline is for **personal, educational and prototyping** use. Don't sell a game with these textures. Read each license yourself; this is not legal advice.

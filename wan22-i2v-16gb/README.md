# Wan 2.2 Image-to-Video (14B GGUF) for 16 GB GPUs

> **Status: draft, not yet test-run.** This workflow was assembled from the official Comfy template and checked against the node source code, but it has not been executed in ComfyUI. The 16 GB target is a design goal, not a measured result.

A personal ComfyUI project that turns one still image and a short motion prompt into a roughly 3-second video, using quantized Wan 2.2 I2V-A14B models.

## What it does

Wan 2.2 A14B splits generation between two expert models. The high-noise model handles the first half of the sampling steps and the low-noise model finishes the second half.

```
High-noise GGUF -> [4-step LoRA] -> Shift ─┐
                                           ├─> KSampler pass 1 ─┐
Image + prompt -> WanImageToVideo ─────────┘                    │
Low-noise GGUF  -> [4-step LoRA] -> Shift ──> KSampler pass 2 <─┘
                                                    │
                         VAE Decode -> Create Video -> Save Video
```

| File | Use it for |
|---|---|
| `wan22_i2v_16gb_4step.json` | Start here. 4 steps with third-party speed LoRAs. |
| `wan22_i2v_16gb_20step.json` | 20-step baseline without LoRAs. Expect it to take much longer. |
| [`examples/`](examples/) | Sample input and output (not added yet). |

### Differences from the official template

This is adapted from Comfy Org's [`video_wan2_2_14B_i2v`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_wan2_2_14B_i2v.json) template and the [Wan 2.2 tutorial](https://docs.comfy.org/tutorials/video/wan/wan2_2).

- The subgraph and its switches are replaced by two flat graphs, so every node is visible.
- `UnetLoaderGGUF` replaces `UNETLoader` to load smaller GGUF models.
- The default is 832 x 480 and 49 frames instead of 640 x 640 and 81 frames.
- The seed is fixed so test runs can be compared.
- The 4-step graph uses lightx2v's 1022 LoRAs instead of the v1 LoRAs in the official template.
- Sampling values (steps, split, cfg, shift, sampler, scheduler) are unchanged from the official template.

## Requirements

- **ComfyUI.** Node layouts were checked against ComfyUI 0.42.0 (frontend 1.57.1). Older versions may differ.
- **Custom nodes:** [city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF). Every other node is built into ComfyUI. Install it with ComfyUI Manager, or manually:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/city96/ComfyUI-GGUF
# Use the Python that runs ComfyUI:
python -m pip install -r ComfyUI-GGUF/requirements.txt
```

Restart ComfyUI afterward.

## Models

No model weights are included. Sizes are in GiB.

### Files used by these workflows

| Role | File | Size | Folder |
|---|---|---|---|
| High-noise model | [Wan2.2-I2V-A14B-HighNoise-Q4_K_S.gguf](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/resolve/main/HighNoise/Wan2.2-I2V-A14B-HighNoise-Q4_K_S.gguf) | 8.15 | `ComfyUI/models/unet/` |
| Low-noise model | [Wan2.2-I2V-A14B-LowNoise-Q4_K_S.gguf](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/resolve/main/LowNoise/Wan2.2-I2V-A14B-LowNoise-Q4_K_S.gguf) | 8.15 | `ComfyUI/models/unet/` |
| Text encoder | [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors) | 6.27 | `ComfyUI/models/text_encoders/` |
| VAE | [wan_2.1_vae.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/vae/wan_2.1_vae.safetensors) | 0.24 | `ComfyUI/models/vae/` |
| 4-step LoRA, high (4-step only) | [wan2.2_i2v_A14b_high_noise_lora_rank64_lightx2v_4step_1022.safetensors](https://huggingface.co/lightx2v/Wan2.2-Distill-Loras/resolve/main/wan2.2_i2v_A14b_high_noise_lora_rank64_lightx2v_4step_1022.safetensors) | 0.59 | `ComfyUI/models/loras/` |
| 4-step LoRA, low (4-step only) | [wan2.2_i2v_A14b_low_noise_lora_rank64_lightx2v_4step_1022.safetensors](https://huggingface.co/lightx2v/Wan2.2-Distill-Loras/resolve/main/wan2.2_i2v_A14b_low_noise_lora_rank64_lightx2v_4step_1022.safetensors) | 0.69 | `ComfyUI/models/loras/` |

The GGUF files come from [QuantStack/Wan2.2-I2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF) and the LoRAs from [lightx2v/Wan2.2-Distill-Loras](https://huggingface.co/lightx2v/Wan2.2-Distill-Loras). Both are community releases, not Comfy Org builds. ComfyUI-GGUF also finds `.gguf` files in `models/diffusion_models/`.

Optional larger quant, not tested here: [Wan2.2-I2V-A14B-HighNoise-Q5_K_M.gguf](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/resolve/main/HighNoise/Wan2.2-I2V-A14B-HighNoise-Q5_K_M.gguf) and [Wan2.2-I2V-A14B-LowNoise-Q5_K_M.gguf](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/resolve/main/LowNoise/Wan2.2-I2V-A14B-LowNoise-Q5_K_M.gguf) (10.05 GiB each).

### Official Comfy Org equivalents

From [Comfy-Org/Wan-2.2](https://huggingface.co/Comfy-Org/Wan-2.2), formerly `Comfy-Org/Wan_2.2_ComfyUI_Repackaged`.

| Role | File | Size | Folder |
|---|---|---|---|
| High-noise model | [wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/diffusion_models/wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors) | 13.31 | `ComfyUI/models/diffusion_models/` |
| Low-noise model | [wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/diffusion_models/wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors) | 13.31 | `ComfyUI/models/diffusion_models/` |
| Text encoder | [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors) | 6.27 | `ComfyUI/models/text_encoders/` |
| VAE | [wan_2.1_vae.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/vae/wan_2.1_vae.safetensors) | 0.24 | `ComfyUI/models/vae/` |
| 4-step LoRA, high | [wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/loras/wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors) | 1.14 | `ComfyUI/models/loras/` |
| 4-step LoRA, low | [wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors](https://huggingface.co/Comfy-Org/Wan-2.2/resolve/main/split_files/loras/wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors) | 1.14 | `ComfyUI/models/loras/` |

To use the official fp8 models, replace each `Unet Loader (GGUF)` with the built-in `Load Diffusion Model` node and reconnect its output. ComfyUI-GGUF is then unnecessary. The official LoRAs can be selected in the same LoRA nodes. Neither substitution has been tested here.

The 14B models use `wan_2.1_vae.safetensors`. `wan2.2_vae.safetensors` is for the 5B model.

## How to run

1. Put the models in the folders above and install ComfyUI-GGUF.
2. Close other programs that use GPU memory.
3. Start ComfyUI and drag the JSON onto the canvas, or use **File > Open** (`Ctrl+O`).
4. Confirm each loader shows the right file, with high and low matched correctly.
5. Upload an image in **Start image**. The placeholder is `example.png`.
6. Rewrite the positive prompt to describe the motion and camera movement you want.
7. Set width and height to match your image.
8. Click **Run** (`Ctrl+Enter`).

## Settings

| Setting | 4-step | 20-step |
|---|---|---|
| Width x height | 832 x 480 | 832 x 480 |
| Length (frames) | 49 | 49 |
| Batch size | 1 | 1 |
| LoRA strength | 1.0 | none |
| Shift (`ModelSamplingSD3`) | 5 | 5 |
| Steps | 4 | 20 |
| CFG | 1.0 | 3.5 |
| Sampler / scheduler | euler / simple | euler / simple |
| Seed | 42, fixed | 42, fixed |
| Pass 1 (high noise) | add noise on, steps 0 to 2, return leftover noise on | add noise on, steps 0 to 10, return leftover noise on |
| Pass 2 (low noise) | add noise off, steps 2 to 10000, return leftover noise off | add noise off, steps 10 to 10000, return leftover noise off |
| FPS | 16 | 16 |
| Container / codec | auto / auto | auto / auto |

At CFG 1 the negative prompt has no effect. It stays in the 4-step graph for consistency with the official template.

## Expected input and output

**Input**

- One still image (PNG, JPG or WebP) with a clear subject.
- The default output is 832 x 480, close to 16:9. `WanImageToVideo` scales and center-crops the image to fit, so a different aspect ratio loses its edges.
- Suggested sizes: 832 x 480 landscape, 480 x 832 portrait, 640 x 640 square. Use multiples of 16.
- An input at least as large as the output avoids upscaling blur.

**Output**

| Property | Default |
|---|---|
| Resolution | 832 x 480 |
| Frames | 49 |
| Frame rate | 16 fps |
| Duration | about 3.1 seconds (81 frames gives about 5.1) |
| Format | MP4 (H.264), no audio |
| Location | `<ComfyUI output folder>/video/wan22_i2v_16gb_4step_00001_.mp4` (or `_20step_`) |

ComfyUI embeds the workflow and prompt in the saved video by default. Check that before sharing a file.

## VRAM and timing

Test machine: NVIDIA GeForce RTX 4070 Ti SUPER (16 GB), 64 GB system RAM, Windows, ComfyUI 0.42.0.

| Run | Quant | Resolution | Frames | Steps | Peak VRAM | Time |
|---|---|---|---|---|---|---|
| 4-step, first run | Q4_K_S | 832 x 480 | 49 | 4 | TBD – measure on first run | TBD – measure on first run |
| 4-step, second run | Q4_K_S | 832 x 480 | 49 | 4 | TBD – measure on first run | TBD – measure on first run |
| 20-step | Q4_K_S | 832 x 480 | 49 | 20 | TBD – measure on first run | TBD – measure on first run |

Launch flags used: TBD – measure on first run

## Node breakdown

| Group | Node (class) | Purpose |
|---|---|---|
| 1. Models | Unet Loader (GGUF) (`UnetLoaderGGUF`) x2 | Loads the high- and low-noise models |
| 1. Models | Load LoRA (`LoraLoaderModelOnly`) x2 | Applies the 4-step LoRAs (4-step only) |
| 1. Models | Load CLIP (`CLIPLoader`) | Loads umt5 with type `wan` |
| 1. Models | Load VAE (`VAELoader`) | Loads the Wan 2.1 VAE |
| 2. Image and prompt | Load Image (`LoadImage`) | Supplies the first frame |
| 2. Image and prompt | CLIP Text Encode (`CLIPTextEncode`) x2 | Encodes the prompts |
| 3. Size and length | `WanImageToVideo` | Builds conditioning and the empty video latent |
| 4. Two-pass sampling | `ModelSamplingSD3` x2 | Sets the sampling shift |
| 4. Two-pass sampling | KSampler (Advanced) (`KSamplerAdvanced`) x2 | Runs the two halves of sampling |
| 5. Output | VAE Decode (`VAEDecode`) | Turns the latent into frames |
| 5. Output | Create Video (`CreateVideo`) | Combines frames at 16 fps |
| 5. Output | Save Video (`SaveVideo`) | Writes the MP4 |

`clip_vision_output` and `ref_pad_image` on `WanImageToVideo` are optional and intentionally left unconnected.

### Verify on first load

- `CreateVideo` and `SaveVideo` store the same widget values as the official template (`[16, 8]` and `[prefix, "auto", "auto"]`). ComfyUI 0.42.0 has extra options on these nodes, so confirm fps is 16 and format and codec are `auto`.
- `add_noise`, `start_at_step`, `end_at_step` and `return_with_leftover_noise` are marked as advanced inputs in ComfyUI 0.42.0 and may be hidden until advanced inputs are shown.
- Node spacing was laid out by hand and may need small adjustments.

No API-format file is included. After a successful run, use **File > Export (API)** to create one.

## Troubleshooting

| Problem | What to try |
|---|---|
| Missing node `UnetLoaderGGUF` | Install ComfyUI-GGUF and its requirements into the Python that runs ComfyUI, then restart. Look for `IMPORT FAILED` in the console. |
| Missing built-in node | Update ComfyUI. |
| Model not in the dropdown, or "value not in list" | Check the folder, then press `R` to refresh. If the file is in a subfolder or has another name, select it manually. |
| `LoadImage` error | Upload an image. `example.png` may not exist in your input folder. |
| Out of memory | Close other GPU apps. Lower length to 33, then lower the resolution. Keep batch size at 1. |
| Shape or channel mismatch | Use `wan_2.1_vae.safetensors` and make sure both models are I2V-A14B, not T2V or 5B. |
| Noisy or broken video | Check that high and low models and LoRAs are not swapped, pass 1 returns leftover noise, and pass 2 starts where pass 1 ends. Do not use 4 steps without the LoRAs. |
| `lora key not loaded` warnings | Confirm the LoRA is an I2V-A14B file. ComfyUI-GGUF describes LoRA support as experimental. |
| Little motion | Describe one clear action and one camera move. Try another seed, or compare with the 20-step graph. |
| Subject is cropped | Match width and height to the image's aspect ratio. |
| Output ignores the image | Make sure `start_image` is connected. |

## Why this matters

This is a personal learning project, not professional work and not an official Comfy template. I am building it to practice the kind of work a ComfyUI template role involves:

- Adapting a large video model to consumer hardware with a 16 GB GPU.
- Laying out a graph that someone else can follow from left to right.
- Documenting models, settings, expected results and common failures.
- Reporting only measurements I have actually taken.

The initial draft of the workflow and docs was prepared with help from an AI assistant, based on Comfy Org's official template. The LoRAs used here were made by lightx2v. I did not train them.

**What I changed after testing:** TBD – fill in after the first run.

## Credits and license

- [Wan 2.2](https://github.com/Wan-Video/Wan2.2) by the Wan team.
- [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) (MIT). See [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
- [QuantStack GGUF conversions](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF), [lightx2v distill LoRAs](https://huggingface.co/lightx2v/Wan2.2-Distill-Loras) and [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF).

The files in this repository are under the [MIT License](../LICENSE). Models and custom nodes keep their own licenses.

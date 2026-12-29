# H3 MaskSwapRemake + MaskVid + SAM3 + Viggle

A ComfyUI workflow for **masked character swap and high-resolution video inpainting** with MiniMax H3, built on `MaskVidExperiments` and the Viggle Remake node pack.

Compared with the original mask inpainting workflow, this Viggle-enhanced variant references the original character's expressions, motion and pose **inside the mask**, so the masked region is more strongly conditioned by its existing content. This brings both advantages and trade-offs depending on the shot.

## Pipeline overview

| Stage | Nodes | Role |
| --- | --- | --- |
| Source & reference | `VHS_LoadVideo`, `LoadImage` | Source video plus reference character image (`<Picture 1>`) |
| Tracking & mask | `SAM3_VideoTrack`, `SAM3_TrackToMask`, `SAM3_TrackPreview`, `DrawBBoxes`, `MVEx_MaskCleanup` | SAM3 video tracking → text-prompted subject mask (`face` by default) → mask cleanup |
| Crop / latent prep | `MVEx_SubjectCrop`, `ResizeImageMaskNode`, `VAEEncode`, `MVEx_MaskToLatentSpace`, `SetLatentNoiseMask`, `SolidMask` | Subject crop, resize, VAE encode, mask in latent space |
| Viggle Remake sampling | `MiniMaxH3ContextWindows`, `ViggleRemakeSliceSourceByWindow`, `RemakeKeyframeUntil`, `RemakeConditioning`, `RemakeNoise`, `ManualSigmas`, `SamplerCustomAdvanced` | Windowed source slicing, keyframe retention, Viggle conditioning & 6-step sigma schedule |
| Uncrop & output | `MVEx_SubjectUncrop`, `VAEDecode`, `VAEDecodeAudio`, `LTXVConcatAVLatent`, `VHS_VideoCombine` | Uncrop back to full frame, decode video + audio, save MP4 |

Frame count is rounded to `17N + 5` via `ComfyMathExpression`, matching the official H3 context window settings (`124 / 39`, pyramid).

## Requirements

### Custom nodes

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) (recent version with built-in SAM3 video nodes and `BlockSparseAttention` / `ModelAttentionBackend`)
- [MaskVidExperiments](https://github.com/drozbay/MaskVidExperiments) — `@drozbay` (`MVEx_*`, `Remake*`, `ViggleRemakeSliceSourceByWindow`, `ManualSigmas`, `SetNode`/`GetNode`)
- [ComfyUI-Viggle-Remake](https://huggingface.co/Viggle/Viggle-Remake) — Viggle Remake ComfyUI node pack
- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) — `ModelPreviewOverrideKJ`, `PreviewAnimation`
- [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) — `VHS_LoadVideo`, `VHS_VideoCombine`

### Models

- UNET: `H3-fl2va_pruned_int8_convrot.safetensors`
- CLIP: `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` (type `minimax`)
- Video VAE: `minimax_h3_video_vae_fp16.safetensors`
- Audio VAE: `minimax_h3_audio_vae_fp32.safetensors`
- Preview TAESD: `taeh3.safetensors` (`ModelPreviewOverrideKJ`)
- SAM3: `sam3.1_multiplex_fp16.safetensors`
- LoRAs: `H3-Viggle_remake_swap_comfyui.safetensors`, `H3-Pika_flex_fl2va_v1_bf16.safetensors`, `H3-Facial-realism-closeup-cp2000.safetensors`
- Sampler: `lcm` with `ManualSigmas` = `1.0, 0.990476, 0.965243, 0.923077, 0.8, 0.631579, 0.0` (6 steps — do not change)

## Usage

1. Place `H3 MaskSwapRemake+MaskVid+Sam3+Viggle.json` in `ComfyUI/user/default/workflows/` and open it in ComfyUI.
2. Load your source video in `VHS_LoadVideo` and the target character image in the two `LoadImage` nodes. Set `frame_load_cap` to match the rounded frame count.
3. Adjust `SAM3_VideoTrack` / `CLIPTextEncode` (`face` by default) to track the region to replace, then check `SAM3_TrackPreview`.
4. Edit `RemakeConditioning` prompt. The prompt should specify at least three points:
   1. A description of the subject to be replaced.
   2. The replacement instruction.
   3. A general description of Picture 1.
   
   For same-character re-rendering and enhancement, also outline the key features of the character in both the video and Picture 1.
5. Keep `RemakeKeyframeUntil` at `0.9` and the `ManualSigmas` schedule unchanged unless you know what you are changing.
6. Queue the workflow; output MP4 is written by `VHS_VideoCombine`.

> Note: Only cached `videopreview` metadata (local file paths / preview URLs) was stripped from the published JSON. All nodes, links, LoRA combinations and sampling parameters are unchanged from the original workflow.

## Credits & attribution

- **Source workflow**: modified from Bilibili creator **「有趣的 80 后程序员」**'s workflow — https://www.bilibili.com/video/BV1Rvt463EyV/
- **Sample demo video**: Bilibili creator **「别拿我手机」**
- **MaskVidExperiments nodes**: thanks to **@drozbay** — https://github.com/drozbay/MaskVidExperiments
- **Viggle Remake**: thanks to **Viggle Research / Viggle AI** — https://huggingface.co/Viggle/Viggle-Remake

This workflow is a combination and adaptation of the above open-source components; all credits remain with their respective authors.

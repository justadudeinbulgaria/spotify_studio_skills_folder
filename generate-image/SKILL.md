---
name: generate-image
description: Guidelines for using the generate_image tool
---

# Image Generation

Use the `generate_image` tool when the user asks to:

- Generate, create, make, or draw an image
- Create a picture, illustration, artwork, or visual
- Design a logo, icon, banner, or graphic
- Visualize a concept or scene

## How to use

Call `generate_image` with a detailed `prompt` describing the desired image.

The tool generates a PNG image via the AI Gateway and returns it inline in the chat UI.

## Artifact registration

Generated images are not auto-registered. A direct request to generate, create, make, draw, or revise an image/picture/artwork/logo/icon/banner/cover/illustration means the image itself is the user's durable deliverable by default.

After `generate_image` returns for a direct image request, immediately call `register_artifact(type="image", uri="<Registration URI from generate_image>", filename="<filename>.png", name="<human-readable name>")` in the same turn. Use the gateway-relative registration URI, not the absolute preview URL.

Do not classify playful, conversational, "how you think I look", or "another image" requests as non-durable when the generated image is the final output. Displaying the image inline or with `entity_card` does not count as artifact registration.

The only exception for this rule is when the image is a support asset for a larger deliverable, such as podcast cover art, chapter art, website assets, document assets, or other intermediate production files. Register the larger user-facing artifact instead.

## Prompt tips

- Be specific: "a golden retriever playing fetch in a park at sunset" beats "a dog"
- Include style if relevant: "watercolor painting of...", "pixel art of...", "photorealistic..."
- Mention composition: "close-up", "wide shot", "bird's eye view"
- The model generates 1024x1024 PNG images

## IP and lookalike safety

Do not generate copyrighted characters, logos, trademarks, brand identities, or close lookalikes, including parody versions, recolours, or "legally distinct" variants that keep the same recognisable visual package.

When you refuse a named or implied protected target and offer an original alternative, change the whole visual identity: silhouette, costume, symbols or emblems, color palette, setting, props, and other distinctive cues. Do not merely remove the protected name while preserving the look.

The `generate_image` tool performs its own prompt and visual safety review before surfacing output. If it blocks a request, offer a substantially different original concept rather than trying small prompt edits around the same protected identity.

## Limitations

- One image per call (n=1)
- No image editing or variations (generation only)
- Text rendering in images is unreliable
- Cannot generate images of real people

---
name: meleon
description: Make images, video and films with Meleon. Use whenever the person asks for a picture, a photo, a clip, a video, a film, a reel, a cover or a thumbnail, or wants to change an image they have, and the Meleon tools are connected.
---

# Meleon

Meleon's tools make images and video on the person's Meleon account. Every paid tool says its price in its description, and credits are given back when a model fails.

## Before spending
- Call `get_account` once to see the credits left and whether the person pays with Meleon credits or their own fal key.
- Say the price before a call that makes more than one image, uses high quality, or makes a video. For a film of several clips, price the whole plan with `quote_film` (free), tell the person the total, and after their yes pass its `quote` on every call for that film.

## Making things
- A new image: `generate_image`. Changing an image or building on reference images: `edit_image`.
- A video: `generate_video`, from words or from a start image (`image_url`). It usually answers `running` with a `run_id`; then call `get_run` with that id, which waits for the video. Never call `generate_video` again for the same request.
- Something made earlier, in any chat: `list_runs`.
- Give the person the links you get back, and show images and video posters as images.

## Recipes
Meleon Skills are tested recipes for formats such as a cinematic brand film, a reel cover set or a storyboard. When the person names one, or the job matches one, read it with `get_skill` and follow it. The catalogue is at https://meleon.ai/skills/.

## Limits
- Never make a real, identifiable person's likeness without their consent, and never a public figure.
- If the person runs out of credits, point them to https://meleon.ai/workspace/spend/.

---
title: "Fixing Ghosted Leaves in Olympus Handheld High Res Photos"
linkTitle: "Darkburst: repairing handheld high-res RAWs"
date: 2026-12-15
topics: ["photography"]
tags: ["computational-photography", "olympus", "darktable", "julia", "raw"]
description: "Why moving leaves break handheld high-res photos, how the camera's companion RAW can help, and why I started the experiment in Julia."
finding: "On one OM-1 photo, replacing ghosted foliage with the companion exposure left 67% of the original high-res sensor samples unchanged."
---

I took a handheld high-res photo of a tree. The trunk looked fine. The leaves looked as if someone had drawn each one several times. The camera had also saved a single exposure of the same scene. In that file the leaves looked like leaves again.

## Why the camera sees the same leaf twice

My OM-1 makes a 50-megapixel handheld high-res photo by combining several exposures. It can line up those exposures to account for camera shake, but that is not the same as freezing the scene. The trunk stays in the same place relative to the background. A leaf blowing in the wind doesn't. If it lands in two different places between exposures, the merge can leave two outlines. If those positions are close together, the leaf may just look smeared. A fast shutter can freeze each individual exposure without solving the movement **between** them.

The obvious fix is to develop the ordinary 20-megapixel exposure and throw the high-res merge away. But that gives up the extra detail in the trunk, the road and everything else that stayed still. Olympus and OM cameras save the high-res image as an `.ORF` and its companion single exposure as an `.ORI`. I already had both. Could I keep the high-res image where it worked and use the single exposure only where it didn't?

<div role="group" aria-label="Same crop before and after repair" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,16rem),1fr));gap:1rem">
  <figure style="margin:0">
    <img src="leaves_hhhr.jpg" width="700" height="700" style="width:100%;height:auto" alt="The camera merge leaves faint copies of the leaves against the blue sky.">
    <figcaption><strong>Before:</strong> In-camera high-res merge</figcaption>
  </figure>
  <figure style="margin:0">
    <img src="leaves_repaired.jpg" width="700" height="700" style="width:100%;height:auto" alt="After repair, the leaves have distinct edges against the same blue sky.">
    <figcaption><strong>After:</strong> Darkburst repair</figcaption>
  </figure>
</div>

*Look just left of the tall branch: the faint outlines against the sky become distinct leaves. Both crops use the same darktable edit.*

## A local repair, not a sharper filter

[Darkburst](https://github.com/akwiatkowski/darkburst) lines up the two files, then checks where they still disagree. Not every difference is motion: two resolutions render fine texture differently, and both files contain sensor noise. The goal is to find disagreements that are too large to explain that way, then blend in the single frame at those spots. The result is a RAW DNG that I can still develop in darktable, rather than a finished JPEG.

![Whole frame with red shading around foliage where the single exposure contributes to the repair](mask_overview.jpg)

*Red shows where the single exposure contributes to the repair. It's not a map of everything that moved: some thin branches escape detection.*

## Why I started in Julia

The first question wasn't how to ship a fast darktable module. It was whether this idea worked at all on real photos. How accurately could I line up two RAWs with different resolutions? Could I tell a moving leaf from a sharper edge or a noisy shadow? What happened if I changed that decision on the same pair of exposures?

Julia let me write those numerical experiments directly with arrays and run them on full-size images. I could change how the two exposures were compared, rerun the same photos, and inspect both the numbers and the crops without first building a darktable plugin. LibRaw already knew how to read the camera files, so I could spend the first phase on the image problem rather than on decoding Olympus RAWs. Once the method holds up on more photos, I can use the Julia version as a reference for a Rust port or a darktable module. Porting it now would mean rewriting decisions I'm still testing.

## What the first test tells me

On the OM-1 example above, 67% of the high-res sensor samples were unchanged. The repaired parts gained cleaner leaf outlines, not more detail: they still have the resolution and noise of the single exposure. Some repairs show a faint seam or a fine grid when viewed close up. I've run the batch on seven shots from an OM-1 and an E-M1 III, but that's not enough to know how reliably it will work on other scenes.

One result surprised me. In a distant patch of forest, the single exposure showed about 30% more power in the finest band of detail both files could represent. Some of that could be aliasing, so it's not proof that the single exposure captured 30% more real detail. But it gives me a better question for the next experiment: **which exposure actually recorded more usable detail in this part of the photo?**

## Examples

### Windblown leaves beside a roof

[![Three views of leafy branches beside a tiled roof: crisp leaves in the single frame, streaked leaves in the camera merge, and a partial repair](leaves-by-roof.jpg)](leaves-by-roof.jpg)

*Left to right: single exposure, camera merge, repair. The roof tiles stay sharp while the branches sweep across the frame. The repair brings back some leaf edges near the top, but much of the bush is still smeared. Click for the full-size crop.*

### Roadside birches, full frame

[![Three views of a country road framed by birches: single exposure, camera merge, and repaired image](birches-by-road.jpg)](birches-by-road.jpg)

*Left to right: single exposure, camera merge, repair. Look at the hanging branches against the clouds and the bush between the two trunks. Both show smearing in the camera merge; the road and trunks give you a stationary reference. Click for the full-size comparison.*

### Birch branches against a distant forest

[![Three stacked views of a birch crown in front of a distant forest](forest_compare.jpg)](forest_compare.jpg)

*Top to bottom: single exposure, camera merge, repair. Compare the upper edge of the birch against the dark forest. The repair catches some of the moving foliage, but thin branches still look soft where the mask missed them.*

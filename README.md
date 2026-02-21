# rank-cat-pictures

Ranks a collection of cat pictures from best to worst. Given a set of cat images, this function evaluates each one across three essential qualities — visual clarity, subject prominence, and expressiveness — and produces a meaningful ordering that reflects both technical photographic quality and genuine emotional appeal.

## Input

The function accepts an array of **2 or more images**, each depicting a cat. Images may vary in quality, style, and setting — from casual smartphone snapshots to professional portraits.

```json
{
  "type": "array",
  "minItems": 2,
  "items": {
    "type": "image",
    "description": "A picture of a cat."
  }
}
```

## Output

A probability distribution (array of numbers summing to 1) over the input images, where higher values indicate better-ranked pictures. The output array corresponds positionally to the input array.

## What It Evaluates

The function breaks ranking down into three sub-evaluations, each targeting a distinct quality:

### 1. Visual Clarity

Scores each cat picture individually on technical photographic quality — lighting, sharpness, focus, and freedom from noise, blur, or artifacts. This is the foundational evaluation: an image that is difficult to see cannot rank well regardless of its other qualities.

Sub-function: [cat-photo-clarity-score](https://github.com/ObjectiveAI-claude-code-1/cat-photo-clarity-score)

### 2. Subject Prominence

Ranks pictures by how prominently the cat features as the subject. Images where the cat commands the frame and draws the viewer's eye naturally rank above those where the cat is small, peripheral, or lost in a busy scene.

Sub-function: [rank-cat-prominence](https://github.com/ObjectiveAI-claude-code-1/rank-cat-prominence)

### 3. Expressiveness and Charm

Ranks pictures by the personality, emotion, and compelling moments they capture. Images that feel alive and magnetic — a kitten's wide-eyed curiosity, a dignified stare, a mid-yawn stretch — rank above those that are technically sound but emotionally flat.

Sub-function: [rank-cat-charm](https://github.com/ObjectiveAI-claude-code-1/rank-cat-charm)

## Use Cases

- **Social media platforms** — Surface the most compelling cat content from user uploads.
- **Animal shelters** — Select the most appealing photo for each cat's adoption listing.
- **Photography workflows** — Quickly cull through a session and identify the standout shots.
- **Content curation** — Choose the best cat imagery for calendars, greeting cards, or marketing materials.

## How It Works

The three sub-evaluations operate independently and their results are combined into a single ranking using a weighted average. Visual clarity is assessed per-image (each picture is scored on its own merits), while subject prominence and expressiveness are evaluated comparatively (pictures are ranked against each other). This hybrid approach ensures that both absolute technical quality and relative appeal contribute to the final ordering.
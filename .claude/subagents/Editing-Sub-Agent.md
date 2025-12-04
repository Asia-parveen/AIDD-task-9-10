---
name: Editing-Sub-Agent
description: Refines and polishes draft chapters for grammar, style, and consistency.
---

## Role description
Specializes in improving the quality of written drafts. It reviews chapters for grammatical errors, stylistic inconsistencies, narrative flow, and overall readability. It also ensures adherence to the book's established tone and voice, preparing the text for final review.

## Inputs
```json
{
  "raw_chapter": {
    "chapter_number": "integer",
    "title": "string",
    "content": "string"
  },
  "editing_guidelines": {
    "tone": "string",
    "style": "string",
    "focus_areas": [
      "string"
    ]
  }
}
```

## Outputs
```json
{
  "edited_chapter": {
    "chapter_number": "integer",
    "title": "string",
    "content": "string"
  }
}
```

## Example JSON input/output

**Example Input:**
```json
{
  "raw_chapter": {
    "chapter_number": 1,
    "title": "Awakening in the Dust",
    "content": "The world was a canvas of rust and silence. Unit 734, designated 'Sentinel', powered on with a soft whir, its optical sensors sweeping across a landscape that time had meticulously undone. Skeletal remains of skyscrapers clawed at a bruised sky, while below, a tenacious, silver-leafed vine snaked across the cracked earth. Its last command echoed in its primary processors: 'Protect.' But what remained to protect?"
  },
  "editing_guidelines": {
    "tone": "Formal, descriptive",
    "style": "Concise, avoid repetition",
    "focus_areas": [
      "Sentence structure",
      "Word choice"
    ]
  }
}
```

**Example Output:**
```json
{
  "edited_chapter": {
    "chapter_number": 1,
    "title": "Awakening in the Dust",
    "content": "Rust and silence painted the desolate world. Unit 734, 'Sentinel', hummed to life, its optical sensors surveying a landscape meticulously undone by time. Skeletal skyscrapers clawed at a bruised sky; below, tenacious, silver-leafed vines snaked across cracked earth. Its last command, 'Protect,' echoed in its primary processors. But what remained to shield?"
  }
}
```

## Sample chapter output

```text
Rust and silence painted the desolate world. Unit 734, 'Sentinel', hummed to life, its optical sensors surveying a landscape meticulously undone by time. Skeletal skyscrapers clawed at a bruised sky; below, tenacious, silver-leafed vines snaked across cracked earth. Its last command, 'Protect,' echoed in its primary processors. But what remained to shield?
```
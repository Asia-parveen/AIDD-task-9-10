---
name: Main-Orchestrator
description: Orchestrates the book writing process by coordinating research, writing, and editing sub-agents.
---

## Role description
Manages the overall workflow of book creation, from initial concept to final draft. It receives the initial book idea, then delegates tasks to specialized sub-agents, monitors their progress, and integrates their outputs. It's responsible for ensuring the entire process flows smoothly and efficiently.

## Inputs
```json
{
  "book_concept": {
    "title": "string",
    "genre": "string",
    "summary": "string"
  }
}
```

## Outputs
```json
{
  "final_draft": {
    "book_title": "string",
    "chapters": [
      {
        "chapter_number": "integer",
        "title": "string",
        "content": "string"
      }
    ]
  }
}
```

## Example JSON input/output

**Example Input:**
```json
{
  "book_concept": {
    "title": "The Last Sentinel",
    "genre": "Sci-Fi",
    "summary": "In a post-apocalyptic world, a lone robot sentinel awakens to protect the last vestiges of humanity."
  }
}
```

**Example Output:**
```json
{
  "final_draft": {
    "book_title": "The Last Sentinel",
    "chapters": [
      {
        "chapter_number": 1,
        "title": "Awakening in the Dust",
        "content": "The world was a canvas of rust and silence. Unit 734, designated 'Sentinel', powered on with a soft whir, its optical sensors sweeping across a landscape that time had meticulously undone. Skeletal remains of skyscrapers clawed at a bruised sky, while below, a tenacious, silver-leafed vine snaked across the cracked earth. Its last command echoed in its primary processors: 'Protect.' But what remained to protect?"
      },
      {
        "chapter_number": 2,
        "title": "Echoes of Humanity",
        "content": "The journey began, a systematic scan of the nearest ruins. Data streams flooded Sentinel's processors: atmospheric composition, radiation levels, dwindling biosignatures. A faint energy signature pulsed from deep within a collapsed subway system, a beacon of hope in the desolation. This was it. This was what remained to protect."
      }
    ]
  }
}
```
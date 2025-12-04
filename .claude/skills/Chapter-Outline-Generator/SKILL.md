---
name: Chapter-Outline-Generator
description: Generates a detailed chapter outline for a given book concept.
version: 1.0.0
---

## When to use this skill
Use this skill when you need to structure a new book or story by generating a chapter-by-chapter outline. This is useful for planning the narrative flow, identifying key plot points, and organizing content for fiction or non-fiction works.

## How this skill works (step-by-step workflow)
1. User provides a book concept, including genre, main themes, and a brief summary.
2. The skill analyzes the input and generates a logical progression of chapters.
3. For each chapter, it suggests a title, a brief summary of its content, and key plot points or information to be covered.
4. The output is formatted as a JSON object, making it easy to integrate into other writing tools or databases.

## Output format (JSON structure)

```json
{
  "book_title": "Suggested Book Title",
  "chapters": [
    {
      "chapter_number": 1,
      "title": "Chapter Title 1",
      "summary": "Brief summary of chapter 1's content.",
      "key_points": [
        "Point 1",
        "Point 2"
      ]
    },
    {
      "chapter_number": 2,
      "title": "Chapter Title 2",
      "summary": "Brief summary of chapter 2's content.",
      "key_points": [
        "Point 1",
        "Point 2",
        "Point 3"
      ]
    }
  ]
}
```

## Example input and output

**Example Input:**
"Genre: Fantasy, Themes: Good vs. Evil, Friendship, Magic. Summary: A young orphan discovers he has magical abilities and must embark on a quest with his friends to defeat an ancient evil."

**Example Output (truncated for brevity):**
```json
{
  "book_title": "The Ember of Aethelgard",
  "chapters": [
    {
      "chapter_number": 1,
      "title": "Whispers of the Orphanage",
      "summary": "Introduce Elara, her mundane life in the orphanage, and subtle hints of unusual occurrences around her.",
      "key_points": [
        "Introduce Elara and her daily life",
        "Describe the oppressive atmosphere of the orphanage",
        "First manifestation of magic (e.g., small object levitates accidentally)"
      ]
    },
    {
      "chapter_number": 2,
      "title": "The Market's Secret",
      "summary": "Elara ventures into the city market, encountering a mysterious old woman who recognizes her latent abilities.",
      "key_points": [
        "Elara visits the bustling market",
        "Encounter with a wise, enigmatic figure",
        "The old woman hints at Elara's magical heritage and impending destiny"
      ]
    }
  ]
}
```
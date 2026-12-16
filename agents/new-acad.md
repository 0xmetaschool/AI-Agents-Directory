# new-acad

**Description**: new-acad embeds an AI agent inside AutoCAD and Civil 3D. It brings its own OpenAI-compatible LLM proxy, tool loop, context compaction and long-term memory, so you only add your model key. The agent drives an in-process C# Civil 3D plugin across 448 methods, with approval, an undo journal and read-back verification on every write.

**Features**:
- Built-in palette agent with LLM proxy, tool loop, context compaction and long-term memory (bring your own model key).
- Civil 3D domain tools: surfaces, alignments, profiles, corridors, pipe networks, grading, parcels, quantities and batch entity edits.
- Approval + undo journal for destructive actions; post-commit read-back verification (verified / actual* fields) on every write.
- Bundled MCP server (35 canonical tools / 274 aliases) for other MCP clients.

**Links**:
- [GitHub](https://github.com/Jjo37/new-acad)
- [Documentation](https://github.com/Jjo37/new-acad/blob/main/ONBOARDING.md)

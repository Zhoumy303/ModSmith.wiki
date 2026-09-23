### 1. Industry Background: The “High Barrier” Dilemma of Minecraft Mod Development

Minecraft is one of the best-selling video games in the world, and its massive player community has generated enormous demand for mods. However, mod development has long been a highly specialized task, requiring developers to master:

- **Java programming** and object-oriented design;
- **Complex mod loader APIs** (Fabric / Forge / NeoForge);
- **Minecraft’s underlying mechanisms** (registries, resource packs, data packs, rendering pipeline);
- **The associated toolchain** (Gradle, mappings and obfuscation, data generation, model JSON, etc.).

For ordinary players, content creators, or small teams without a programming background, there is a huge learning gap between “having a mod idea” and “making a playable mod.” As a result, many ideas never get past the conceptual stage, and the supply of community content is far from saturated.

### 2. Limitations of Existing AI Tools: The Gap from “Chat” to “Engineering”

In recent years, large language models (LLMs) have made significant progress in code generation, but applying them directly to mod development still faces three major pain points:

- **API hallucination**: LLMs may generate nonexistent Fabric API calls or confuse interfaces from different Minecraft versions;
- **Unverifiable**: Generated code often cannot compile directly and lacks a global understanding of the project structure;
- **Non-editable**: If users want to tweak a parameter (such as the hunger value restored by a food), they can only regenerate the entire file, with no incremental modification.

The community urgently needs a solution that can **leverage LLM natural language understanding while ensuring that the output code is compilable, editable, and rollback-capable**.

### 3. Project Positioning: An AI-Driven Mod Generation MVP

This project aims to build an **AI-native development tool MVP** for Minecraft Fabric mod development. Its core idea is to **decouple “user intent” from “code implementation.”** By introducing a structured “Mod Content Blueprint” layer, the LLM is only responsible for translating natural language into a verifiable JSON blueprint, and then a deterministic code generator translates the blueprint into complete, compilable Java/JSON project files.

Compared with directly letting LLMs write code, this architecture has the following advantages:

- **Predictable**: LLM output is constrained at the blueprint level, preventing hallucinations from directly polluting the final code;
- **Verifiable**: Blueprints can be strictly validated via JSON Schema, and errors can be intercepted before generation;
- **Editable**: Users can modify individual fields in the blueprint and regenerate, without rewriting all code;
- **Extensible**: The blueprint structure supports expansion from simple items to complex types such as food, tools, blocks, and entities.

### 4. Core Approach: Blueprint + Deterministic Generation + Compile-Verification Loop

The MVP’s technical route is divided into three layers:

1. **LLM parsing layer**: Receives user natural language descriptions, combines the blueprint Schema and few-shot examples, and generates structured blueprint JSON;
2. **Deterministic generation layer**: Based on a Fabric project template, uses tools such as JavaParser / JavaPoet to translate the blueprint into Java classes, resource files, and data files;
3. **Verification and feedback layer**: Automatically runs `./gradlew build`; if compilation fails, feeds the error log back to the LLM to correct the blueprint, with a maximum of 3 retries, forming a closed loop.

This approach references ModCrafting’s “three-mode intelligent routing” design. In the MVP phase, priority is given to implementing two modes: **Chat** (concept Q&A) and **Execute** (direct generation), with **Plan** (structured planning) introduced later to support user confirmation and incremental modification.

### 5. Target Users and Expected Value

- **Target users**: Players with mod ideas but lacking programming ability, content creators, and students in educational settings;
- **Short-term value**: Validate the feasibility of “natural language → compilable mod” and get the minimal closed loop working;
- **Long-term value**: Lower the barrier to mod development, unleash community creativity, and form a full-chain automation tool from idea to release.
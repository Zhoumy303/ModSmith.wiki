# ModSmith MVP Development Task List

Based on your MVP design document, I have broken the development work into **12 executable tasks**. Each task has clear inputs, outputs, acceptance criteria, and estimated time. It is recommended to complete them in order, and each task should produce a verifiable result.

---

## Task 0: Project Initialization and Environment Setup

**Goal**: Create the Python project skeleton and configure dependencies and the development environment.

**Steps**:
1. Create the project directory `modsmith/`.
2. Initialize a Python project (recommended: `poetry` or `venv + pip`).
3. Add dependencies:
   - `openai` or `anthropic` (LLM calls)
   - `jsonschema` (blueprint validation)
   - `jinja2` (Java/JSON template rendering)
   - `pillow` (placeholder texture generation)
   - `typer` or `click` (CLI framework)
   - `rich` (beautified terminal output)
4. Create the directory structure:
   ```
   modsmith/
   ├── modsmith/
   │   ├── __init__.py
   │   ├── cli.py
   │   ├── blueprint/
   │   │   ├── schema.json
   │   │   ├── validator.py
   │   │   └── examples/
   │   ├── llm/
   │   │   └── client.py
   │   ├── generator/
   │   │   ├── project.py
   │   │   ├── java.py
   │   │   ├── resources.py
   │   │   └── textures.py
   │   ├── verifier/
   │   │   └── gradle.py
   │   └── templates/
   │       ├── fabric-project/
   │       ├── java/
   │       └── resources/
   ├── tests/
   ├── pyproject.toml
   └── README.md
   ```

**Acceptance Criteria**: `poetry install` or `pip install -e .` succeeds, and `modsmith --help` displays CLI help.

**Estimated Time**: 0.5 day

---

## Task 1: Define the Blueprint Schema

**Goal**: Write a JSON Schema file that specifies the structure and constraints of the blueprint.

**Steps**:
1. Define the schema in `modsmith/blueprint/schema.json`, covering:
   - Global fields: `mod_id`, `package_name`, `minecraft_version`, `fabric_loader_version`
   - `items` array, where each item contains:
     - Required: `id`, `type`, `display_name_en`
     - Optional: `display_name_zh`, `texture`
     - `type` enum: `basic`, `food`, `fuel`, `tool`
     - Fields conditionally required based on `type` (e.g., `food` requires `nutrition`, `saturation`, `always_edible`, `effects`)
2. Handwrite 2–3 example blueprints and place them under `modsmith/blueprint/examples/` for few-shot prompting.

**Acceptance Criteria**: Example blueprints pass `jsonschema.validate()`; invalid blueprints (e.g., missing required fields) are rejected.

**Estimated Time**: 0.5 day

---

## Task 2: Prepare the Fabric Project Template

**Goal**: Create a parameterized project template based on `fabric-example-mod`.

**Steps**:
1. Copy `fabric-example-mod` to `modsmith/templates/fabric-project/`.
2. Replace the following with Jinja2 placeholders:
   - `build.gradle`: `mod_id`, `version`, `package_name`
   - `gradle.properties`: `minecraft_version`, `fabric_loader_version`
   - `fabric.mod.json`: `id`, `name`, `entrypoints`, `depends`
   - Main entry class `ExampleMod.java`: package name, `MOD_ID`
3. Ensure all files that need dynamic generation in the template use `{{ variable }}` syntax.

**Acceptance Criteria**: Rendering the template with a set of fake data produces a compilable Fabric project.

**Estimated Time**: 1 day

---

## Task 3: Implement the LLM Calling Module

**Goal**: Wrap LLM calls so that natural language input produces structured blueprint JSON.

**Steps**:
1. Implement `generate_blueprint(user_input: str) -> dict` in `modsmith/llm/client.py`.
2. Build the System Prompt, including:
   - Role definition: "You are a Minecraft mod blueprint generator."
   - Complete Schema definition
   - 2–3 few-shot example blueprints
   - Output format requirement: "Output only JSON, nothing else."
3. Call the LLM API (Claude or DeepSeek), enabling JSON mode if supported.
4. Parse the response into a Python dict; raise an exception if parsing fails.

**Acceptance Criteria**: Inputting "create an apple that restores 4 hunger points when eaten" returns a blueprint dict that conforms to the Schema.

**Estimated Time**: 1 day

---

## Task 4: Implement the Blueprint Validation Module

**Goal**: Strictly validate the LLM-output blueprint and feed failures back to the LLM for correction.

**Steps**:
1. Implement `validate_blueprint(blueprint: dict) -> None` in `modsmith/blueprint/validator.py`.
2. Use `jsonschema` to load `schema.json` and validate.
3. Catch validation errors and format them into human-readable text.
4. Integrate retry logic into `generate_blueprint`:
   - If validation fails, append the error message to the prompt and let the LLM regenerate.
   - Retry up to 3 times.

**Acceptance Criteria**: Passing a blueprint missing required fields raises a clear error; passing a valid blueprint validates successfully.

**Estimated Time**: 0.5 day

---

## Task 5: Implement the Project Generator (Template Rendering)

**Goal**: Generate a complete Fabric project directory from the blueprint.

**Steps**:
1. Implement `generate_project(blueprint: dict, output_dir: Path) -> None` in `modsmith/generator/project.py`.
2. Use Jinja2 to render templates:
   - Read all files under `modsmith/templates/fabric-project/`.
   - Replace `{{ mod_id }}`, `{{ package_name }}`, etc. with values from the blueprint.
   - Handle package path conversion (`com.example` → `com/example`).
3. Create the output directory and write the rendered files to the correct paths.
4. For multiple items, generate the corresponding Java classes and resource files (see Task 6).

**Acceptance Criteria**: Given a blueprint containing only basic information, a complete project directory is generated, and the directory structure matches `fabric-example-mod`.

**Estimated Time**: 1 day

---

## Task 6: Implement the Java Code Generator

**Goal**: Generate the corresponding Java registration code for each item.

**Steps**:
1. Implement item registration code generation in `modsmith/generator/java.py`.
2. For the MVP, adopt the approach of **generating independent classes** to avoid modifying existing files:
   - Generate `ModItemsGenerated.java`, containing registration code for all items.
   - Generate `ModItemIdsGenerated.java`, containing IDs for all items.
   - Call `ModItemsGenerated.initialize()` in the main entry class.
3. Generate different code based on the item `type`:
   - `basic`: `new Item.Properties()`
   - `food`: `new Item.Properties().food(...)`, including `FoodProperties` and `Consumable`
   - `fuel`: Register `FuelValueEvents` in `initialize()`
   - `tool`: Generate `SwordItem`, `AxeItem`, etc. according to the tool type
4. Use Jinja2 templates to render Java code, ensuring syntactic correctness.

**Acceptance Criteria**: After generating code for each item type, the project compiles via `./gradlew build`.

**Estimated Time**: 2 days

---

## Task 7: Implement the Resource File Generator

**Goal**: Generate model JSON, translation files, and client item definitions for each item.

**Steps**:
1. Implement in `modsmith/generator/resources.py`:
   - Generate `assets/<mod_id>/items/<id>.json` (client item definition)
   - Generate `assets/<mod_id>/models/item/<id>.json` (model, `item/generated` or `item/handheld`)
   - Update `assets/<mod_id>/lang/en_us.json` and `zh_cn.json` (append translation key-value pairs)
2. For multiple items, merge and write into the same `en_us.json` and `zh_cn.json`.
3. Ensure paths and filenames conform to Fabric specifications.

**Acceptance Criteria**: The generated resource files allow the item to display the correct name and model in-game.

**Estimated Time**: 1 day

---

## Task 8: Implement the Texture Generator

**Goal**: Generate placeholder textures for each item or call an image API.

**Steps**:
1. Implement `generate_texture(item_id: str, output_path: Path, size: int = 16) -> None` in `modsmith/generator/textures.py`.
2. In the MVP phase, use Pillow to generate placeholder images:
   - Create a 16x16 pixel PNG.
   - Use the hash of the item ID to generate a random color, ensuring each item has a different color.
   - Optionally, draw simple geometric shapes (circles, squares) as placeholders.
3. If the blueprint has a `texture` field and it is not `"auto"`, copy the texture from the specified path.
4. Later, this can be extended to call DALL-E or Stable Diffusion APIs.

**Acceptance Criteria**: Each item has a corresponding PNG texture file that displays correctly in-game.

**Estimated Time**: 0.5 day

---

## Task 9: Implement the Compile Verification Module

**Goal**: Automatically run `./gradlew build` and feed failures back to the LLM to correct the blueprint.

**Steps**:
1. Implement `run_gradle_build(project_dir: Path) -> BuildResult` in `modsmith/verifier/gradle.py`.
2. Use `subprocess.run` to execute `./gradlew build` (use `gradlew.bat` on Windows).
3. Capture stdout and stderr, and parse whether it succeeded.
4. Implement `build_with_retry(blueprint, max_retries=3)`:
   - Generate project files → compile → if it fails, send the error log and current blueprint to the LLM, let the LLM correct the blueprint → regenerate → compile again.
5. Return the final result (success/failure) and error log.

**Acceptance Criteria**: Given a blueprint that causes a compilation failure (e.g., missing required fields), the system can automatically correct it and eventually compile successfully.

**Estimated Time**: 1.5 days

---

## Task 10: Implement Packaging and Output

**Goal**: Package the generated project as a zip or output a jar.

**Steps**:
1. Add `package_project(project_dir: Path, output_path: Path) -> None` to `modsmith/generator/project.py`.
2. Use `shutil.make_archive` to package the project directory as a zip.
3. If compilation succeeds, you can also copy the jar under `build/libs/` to the output directory.
4. Provide CLI parameters so users can choose the output format.

**Acceptance Criteria**: After generation, a zip file is obtained at the specified path, and the extracted project can be compiled.

**Estimated Time**: 0.5 day

---

## Task 11: Implement the CLI Entry Point

**Goal**: Provide a user-friendly command-line interface.

**Steps**:
1. Use `typer` in `modsmith/cli.py` to define commands:
   - `modsmith generate "description"`: main command to generate a mod.
   - `--output/-o`: specify the output directory.
   - `--format/-f`: output format (zip/jar).
   - `--verbose/-v`: show detailed logs.
2. Integrate all modules:
   - Call `generate_blueprint` to obtain the blueprint.
   - Display the blueprint for user confirmation (optional).
   - Call `generate_project` to generate files.
   - Call `build_with_retry` to compile and verify.
   - Call `package_project` to package.
3. Use `rich` to beautify output: progress bars, success/failure messages, error highlighting.

**Acceptance Criteria**: `modsmith generate "create an apple that restores 4 hunger points when eaten"` runs end-to-end and finally outputs a compilable zip.

**Estimated Time**: 1 day

---

## Task 12: End-to-End Testing and Documentation

**Goal**: Validate the entire MVP flow and write usage documentation.

**Steps**:
1. Write test cases:
   - Test blueprint Schema validation.
   - Test LLM calls (mock API).
   - Test the file generator (compare generated results with expectations).
   - Test compile verification (using a real Gradle build).
2. End-to-end testing:
   - Input multiple descriptions (basic item, food, fuel, tool) and verify that all produce compilable projects.
   - Test the generated mod in-game.
3. Write the README:
   - Project introduction, installation method, usage examples.
   - Blueprint Schema explanation.
   - FAQ.
4. Record a demo video or GIF.

**Acceptance Criteria**: All tests pass; the README is clear and complete; the demo shows the complete flow from natural language to a playable mod.

**Estimated Time**: 2 days

---

## Total Time Estimate

| Task | Time |
|------|------|
| 0. Project initialization | 0.5 day |
| 1. Blueprint Schema | 0.5 day |
| 2. Fabric project template | 1 day |
| 3. LLM calling module | 1 day |
| 4. Blueprint validation module | 0.5 day |
| 5. Project generator | 1 day |
| 6. Java code generator | 2 days |
| 7. Resource file generator | 1 day |
| 8. Texture generator | 0.5 day |
| 9. Compile verification module | 1.5 days |
| 10. Packaging and output | 0.5 day |
| 11. CLI entry point | 1 day |
| 12. End-to-end testing and documentation | 2 days |
| **Total** | **13 days** |
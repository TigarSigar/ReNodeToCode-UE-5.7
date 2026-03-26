# ReNodeToCode for Unreal Engine 5.7

Community-maintained Unreal Engine 5.7 port of `NodeToCode`.

This fork keeps the original editor workflow and adds two translation paths:

- `Cloud mode`: Blueprint graph -> JSON -> LLM provider -> generated code shown in the plugin window
- `Local Codex handoff mode`: Blueprint graph -> JSON files saved locally for Codex-assisted implementation without any API key

Tested on `Unreal Engine 5.7.2` on `Win64`.

![NodeToCode UI](assets/Image_NodeToCode_BlueprintTranslation.jpg)

## What is included

- Full plugin source
- Plugin content/resources/config
- Prebuilt `Win64` editor binaries for easier installation in Blueprint-only projects
- UE 5.7 compatibility fixes
- Local Codex handoff workflow

## Installation

### Option 1: Clone into a project

Clone this repository into your Unreal project's `Plugins/NodeToCode` folder:

```bash
git clone https://github.com/vacek225/ReNodeToCode-UE-5.7.git Plugins/NodeToCode
```

Then open the `.uproject`.

### Option 2: Download ZIP

1. Download the repository as ZIP.
2. Extract it into `<YourProject>/Plugins/NodeToCode`.
3. Open the project in Unreal Engine 5.7.

## First launch behavior

- On `Win64`, the included editor binaries should allow the plugin to load even in Blueprint-only projects.
- On other platforms, or if Unreal requests a rebuild, place the plugin in a C++ project and let Unreal rebuild it.

## How to use

1. Open any Blueprint.
2. In the Blueprint editor toolbar, open `Node to Code`.
3. Choose one of the following:

- `Translate Blueprint Graph to Code`
  - Uses the configured cloud provider.
  - Requires API credentials in `Project Settings -> Plugins -> Node to Code`.
- `Create Local Codex Handoff`
  - Does not call any cloud provider.
  - Saves the Blueprint JSON handoff to:
    - `Saved/NodeToCode/LocalHandoffs/...`
  - Use this when you want Codex to read the handoff files and implement C++ locally.
- `Copy Blueprint JSON`
  - Copies the serialized Blueprint JSON to the clipboard.

## Cloud mode setup

Configure the plugin under:

`Edit -> Project Settings -> Plugins -> Node to Code`

Supported provider flow depends on the plugin configuration already present in the source. Cloud mode requires the appropriate API key for the selected provider.

## Local Codex handoff mode

When you use `Create Local Codex Handoff`, the plugin creates:

- a formatted Blueprint JSON file
- a minified Blueprint JSON file
- a `N2C_Codex_Handoff.md` note with the saved path

This mode is useful when you want to keep Blueprint extraction inside Unreal, but do code generation and implementation locally with Codex.

## Compatibility notes

- Ported conservatively from the older UE 5.5-oriented plugin codebase
- Adjusted for UE 5.7 loading/build behavior
- Includes a fix for the UE 5.7 crash path caused by the processing blur overlay on some systems

## Repository structure

- `Source/` - plugin source
- `Content/` - plugin content
- `Resources/` - icons/resources
- `Config/` - plugin config
- `Binaries/Win64/` - prebuilt Win64 editor binaries

## Credits

- Original plugin concept and upstream implementation: Protospatial
- UE 5.7 port and local handoff additions in this fork: `TigarSigar`

## Support

- Issues: [GitHub Issues](https://github.com/vacek225/ReNodeToCode-UE-5.7/issues)
- Repository: [ReNodeToCode-UE-5.7](https://github.com/vacek225/ReNodeToCode-UE-5.7)

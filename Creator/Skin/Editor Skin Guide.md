# Editor Skin Guide

Editor skins change the appearance of notes, the playfield, and optional visual modules in Malody V's chart editor. They are configured separately from the skin used during play. Editor assets live in `editor/` and must be referenced by the editor configuration.

For configuration fields, targets, layout values, and Lua interfaces, see [Editor Skin Format and API](Editor%20Skin%20Format%20and%20API.md).

## Supported modes

The visual editor skin workspace is available for Key (including Pro), Catch, Ring, Slide, and Cube. Step and DJ do not have an editor-skin workspace. Pad and Live can import or export editor configuration, but do not have visual authoring in the skin composer.

An editor skin only affects the chart editor. It does not change gameplay note images or gameplay Lua. Existing skins without an `editor` configuration keep the editor's default appearance.

## Create an editor skin

1. Open the skin composer for a supported mode and select **Chart editor**. The **Gameplay** and **Chart editor** views share one skin draft.
2. Use **Objects** to choose the playfield, a note style, a module, or the editor script. Edit its properties in the side panel. Skin name and author remain in the **Skin information** panel.
3. Use **Add style** to choose a note or playfield target. Assign an image or color, adjust alpha, and add conditions when one target needs different appearances. Later matching styles take precedence.
4. Use **Add module** for an image, solid color, frame animation, text, number, or fill image. Modules can be arranged in layers and positioned on the reference canvas.
5. Use the Mini preview to select visible notes, note parts, playfield elements, and modules. **Full editor** opens the same test editor and returns to the skin workspace without discarding its state.
6. Use **Play / Pause** and **Restart** to check styles, modules, animations, and Lua against the test chart. The test session is isolated from the chart library.
7. Select **Save skin** to commit the skin draft.

The initial Mini preview uses an in-memory example chart. **Load chart** can choose an imported library chart of the same mode or recreate the example. Key also lets you choose normal or Pro. The selected chart is loaded as a temporary test copy. Imported-format charts and their derived audio remain temporary.

## Layout and assets

The layout panel controls overall field offset, judgment-line offset, grid line widths, and mode-specific field sizing. Key, Ring, and Cube use a shared lane width and gap. Catch and Slide use field width. Key also exposes note inset and thickness. Values use a reference canvas with height 1080 units, not device pixels. The configuration fields are described in [Editor Skin Format and API](Editor%20Skin%20Format%20and%20API.md#field-layout).

Place editor-specific images and scripts under `editor/`. Play-skin images are not automatically used by editor styles. Importing an asset ZIP stages assets only and does not replace the editor configuration. Frame images are imported as a sequence from the first frame. The remaining frames must be present in the same directory.

## Configuration and package workflows

Use **Export editor skin config** and **Import editor skin config** to transfer the `editor` extension and its referenced resources. An exported `editor-config.json` is a standalone configuration file. Keep its sibling `editor/` folder with it when importing scripts or images. Imported files enter the current draft and become part of the installed skin only after **Save skin**. Pad and Live expose these configuration actions from the local skin list.

Use a full `.msp` package when the recipient needs the complete skin. Full package export, ordinary upload, and Workshop publishing use a copy of the current draft. They do not implicitly save the installed skin. An imported asset ZIP adds assets to the draft and leaves the current configuration in place.

## Save the test chart separately

**Save chart** saves chart data, not the skin. It is available only for a modified native `.mc` chart that can be written back to its original source, and requires three separate confirmations. The example chart and charts converted from other formats are temporary and cannot be saved as chart files from this session.

After a successful chart save, the editor keeps its undo and redo history. Undoing later changes the in-memory test chart and does not restore the previously saved file. Switching charts or leaving the session prompts separately about unsaved test-chart edits. Cancelling the close keeps the session. Choosing not to save exits without committing the skin draft.

## Minimal reusable example

Import the [Editor Skin Demo MSP](../../Demo/EditorSkin/Editor%20Skin%20Demo.msp) from the local skins screen. To apply the example to an existing Key skin, use **Import editor skin config** and select the [example configuration](../../Demo/EditorSkin/editor-config.json). Keep its [script](../../Demo/EditorSkin/editor/first-rail.elua) inside the `editor/` directory alongside the configuration. Open **Chart editor** and check a test chart with notes on multiple rails. The style colors Key notes cyan, and the script changes first-rail notes to magenta.

## Lua preview

Set `script` to an `.elua` file under `editor/`. `Meta.Script` is not run automatically in the editor. To reuse gameplay Lua, set the editor script to an existing `.lua` file or load it explicitly from an `.elua` script. Editor images still need their own declarations. The example [Lua script](../../Demo/EditorSkin/editor/first-rail.elua) uses `OnEditorNote` to change note appearance. The callback does not change chart data or the note's editing hit area. See [Editor Skin Format and API](Editor%20Skin%20Format%20and%20API.md#lua-script) for supported interfaces and how the editor runtime differs from gameplay and composer preview.

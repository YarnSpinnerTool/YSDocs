---
description: >-
  Build your own dialogue UI scene that still uses the default Line Presenter
  and Options Presenter scripts, and wire everything in the Godot inspector.
---

# Building a Custom Dialogue UI with the Default Presenters

This guide is for when you want your **own** Control layout for lines and options, but you still want to use Yarn Spinner for Godot's built-in **Line Presenter** and **Options Presenter** scripts. You are not writing a new `DialoguePresenterBase` implementation here. If you need that instead, see [Creating Custom Dialogue Presenters](custom-dialogue-presenters.md).

{% hint style="info" %}
Older docs and issues sometimes say "Line View" / "Options List View". In current Yarn Spinner for Godot those components are named **Line Presenter** and **Options Presenter**.
{% endhint %}

The built-in scene `addons/YarnSpinner-Godot/Scenes/DefaultDialogueSystem.tscn` is a complete reference for the hierarchy and inspector wiring described below. You can duplicate that scene and restyle it, or build an equivalent tree from scratch.

## What you need

| Piece | Role |
| --- | --- |
| A **Dialogue Runner** | Runs the Yarn Project and sends lines/options to presenters. |
| A **Line Presenter** node | Shows one line at a time using your line UI Controls. |
| An **Options Presenter** node | Shows choices using instances of an Option Item packed scene. |
| An **Option Item** packed scene | One selectable option row (script `OptionItem` plus a `BaseButton` and `RichTextLabel`). |
| Optional **LinePresenterButtonHandler** | Hooks a Continue button so the player can hurry or advance the current line. |

The Dialogue Runner's **Dialogue Presenters** list should include both your Line Presenter and Options Presenter nodes (the default scene uses `NodePath("../LinePresenter")` and `NodePath("../OptionsPresenter")` relative to the runner).

## 1. Scene outline

A minimal custom UI looks like this (names are suggestions; match whatever you prefer, then assign paths in the inspector):

```text
DialogueSystem (Control)
├── DialogueRunner          # DialogueRunner.cs
├── LinePresenter           # LinePresenter.cs
│   ├── PresenterControl    # Control shown/hidden / faded for lines
│   │   ├── CharacterNameText   # RichTextLabel (optional)
│   │   ├── LineText            # RichTextLabel
│   │   └── ContinueButton      # Button (optional)
│   └── LinePresenterButtonHandler  # LinePresenterButtonHandler.cs (optional)
└── OptionsPresenter        # OptionsPresenter.cs
    └── PresenterControl    # Control shown/hidden / faded for options
        ├── LastLineCharacterNameText  # RichTextLabel (optional)
        ├── LastLineText               # RichTextLabel (optional)
        └── VBoxContainer              # optionParent; OptionItem instances spawn here
```

Also keep a reusable packed scene for one option, for example based on `addons/YarnSpinner-Godot/Scenes/OptionItem.tscn`:

```text
OptionView (PanelContainer + OptionItem.cs)
├── Button          # BaseButton
└── RichTextLabel   # option text
```

## 2. Build the line UI

1. Create a `Control` node and attach the **LinePresenter** script (`addons/YarnSpinner-Godot/Runtime/Async/LinePresenter.cs`).
2. Under it, create another `Control` that will hold everything visual for a line (background, name, body text, continue button). This is your **Presenter Control**.
3. Add a `RichTextLabel` for the line body.
4. Optionally add a second `RichTextLabel` for the speaking character's name, and (if the name lives on its own Control) a container `CanvasItem` you can show or hide with the name.
5. Optionally add a `Button` labeled Continue.

### Line Presenter inspector fields

Assign these on the Line Presenter node (names match the exported properties on `LinePresenter`):

| Property | Assign to |
| --- | --- |
| Dialogue Runner | Your `DialogueRunner` node |
| Presenter Control | The Control that wraps the line UI |
| Line Text | The body `RichTextLabel` |
| Character Name Text | Optional name `RichTextLabel` |
| Character Name Container | Optional `CanvasItem` for the name (often the same node as Character Name Text) |
| Show Character Name In Line View | Used when Character Name Text is empty: whether the name stays inside Line Text |
| Use Fade Effect / Fade Up Duration / Fade Down Duration | Fade the Presenter Control's modulate alpha when lines appear and dismiss |
| Auto Advance / Auto Advance Delay | If Auto Advance is on, the presenter finishes after effects (and optional delay) without waiting for input |
| Typewriter group (`typewriterStyle`, `lettersPerSecond`, `wordsPerSecond`, `customTypewriter`) | How text reveals |
| Convert HTML To BBCode | Optional `<>` to `[]` conversion for Godot BBCode |
| Event Handlers | Array of `ActionMarkupHandler` nodes; include your `LinePresenterButtonHandler` here if you use one |

### Continue button

1. Add a child node with the **LinePresenterButtonHandler** script.
2. Set **Continue Button** to your Button.
3. Set **Dialogue Runner** to the same runner.
4. Put this handler into the Line Presenter's **Event Handlers** array.

When the button is pressed, the handler calls `DialogueRunner.RequestHurryUpLine()` while the line is still revealing, or `DialogueRunner.RequestNextLine()` after display is complete. That matches the default Dialogue System behaviour.

## 3. Build the options UI

1. Create a `Control` node and attach the **OptionsPresenter** script (`addons/YarnSpinner-Godot/Runtime/Async/OptionsPresenter.cs`).
2. Under it, create a **Presenter Control**.
3. Add a child container (a `VBoxContainer` works well) that will hold spawned option rows. This is **Option Parent**. Prefer making Option Parent a descendant of Presenter Control so showing/hiding/fading the presenter also covers the options.
4. Optionally add `RichTextLabel`s for the last line of dialogue and its character name, if you want the prompt above the choices.

### Option Item packed scene

1. Duplicate or recreate `addons/YarnSpinner-Godot/Scenes/OptionItem.tscn`.
2. Root Control should use the **OptionItem** script.
3. Assign **Text** to a `RichTextLabel` and **Button** to a `BaseButton` (often a full-rect `Button` behind or around the label).
4. Save it as a packed scene in your project.

`OptionsPresenter` instantiates that packed scene once per available option and parents the instances under Option Parent.

### Options Presenter inspector fields

| Property | Assign to |
| --- | --- |
| Presenter Control | Control that wraps the options UI |
| Option Item Prefab | Your Option Item packed scene |
| Option Parent | Node that receives spawned Option Item instances |
| Last Line Text / Last Line Container | Optional last-line prompt |
| Last Line Character Name Text / Last Line Character Name Container | Optional name for that last line |
| Show Unavailable Options | If on, unavailable options still appear but their buttons stay disabled |
| Use Fade Effect / Fade Up Duration / Fade Down Duration | Fade Presenter Control when options appear and after a choice |

## 4. Hook the Dialogue Runner

1. Select your **Dialogue Runner**.
2. Assign your Yarn Project and start node as usual (see [Quick Start](../../godot-quick-start.md)).
3. In **Dialogue Presenters**, add both the Line Presenter and Options Presenter nodes.
4. On the Line Presenter, set **Dialogue Runner** back to this runner (needed for advancement helpers and some presenter behaviour).

Save the scene and run. Lines should appear in your line Presenter Control; when the Yarn script hits options, Option Item instances should appear under Option Parent.

## 5. Restyling without replacing the scripts

Because the default presenters only need the exported node references above, you can:

- Change anchors, themes, fonts, and ColorRects freely.
- Put the Presenter Controls in screen space or under a SubViewport / world-space Control for world-space dialogue (layout is yours; the presenter scripts still only toggle visibility and text).
- Keep using `OptionItem.tscn` as a visual template while only changing its theme or text sizing.

You do **not** need to subclass `LinePresenter` or `OptionsPresenter` for a custom look.

## 6. When to leave the default presenters

Build a custom `DialoguePresenterBase` (see [Creating Custom Dialogue Presenters](custom-dialogue-presenters.md)) when you need behaviour the default scripts do not expose—for example a radial dialogue wheel, voice-over-only presentation, or option UX that is not a list of `OptionItem` buttons.

## Related pages

* [Line Presenter](line-presenter.md)
* [Options Presenter](options-presenter.md)
* [Creating Custom Dialogue Presenters](custom-dialogue-presenters.md)
* [Dialogue Runner](../dialogue-runner.md)
* [Quick Start](../../godot-quick-start.md)

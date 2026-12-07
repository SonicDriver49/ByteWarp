# ByteWarp

A TurboWarp-inspired Scratch mod — visual block programming editor that compiles projects for speed.

## Run locally / on CodeSandbox

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173).

## What's already built

- Full Scratch-style block palette (Motion, Looks, Sound, Events, Control, Sensing, Operators, Variables, Lists, My Blocks + extensions)
- Draggable / snappable blocks in the workspace
- Stage + sprite panel
- Undo / redo
- Save points (browser localStorage)
- Load & save `.sb3` project files
- Extension gallery UI hooks

## Project layout

```
src/
  components/
    editor/     # Editor, CodeArea, Block, Stage, Toolbar, etc.
    ui/         # shadcn-style UI primitives
  lib/
    blocks.ts       # All block definitions
    script-tree.ts  # Block tree helpers (snap, detach, insert)
    editor-state.ts # Project state, undo, save
    sb3.ts          # .sb3 import / export
    utils.ts
  main.tsx
  styles.css
```

## Next steps you might want

1. Green-flag runtime so blocks actually execute on the stage
2. More TurboWarp-style Advanced Settings (60 FPS, Warp Timer, Remove Limits)
3. Custom stage size
4. Costumes / Sounds editors
5. Real collaboration / cloud variables

## Notes

This project was extracted from a Lovable prototype and converted to a plain Vite + React + Tailwind v4 setup so it runs on CodeSandbox / locally without Lovable-specific dependencies.

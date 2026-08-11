# Wake Forest — Old Gold & Black

An **unofficial** Visual Studio Code theme suite inspired by Wake Forest University's Old Gold and Black palette and the warm stone, brick, and greenery of the Reynolda campus.

## Included themes

### Wake Forest: Deacon Dark

A warm near-black editor with Old Gold focus states, cream text, and balanced jewel-tone syntax colors. Designed for long coding sessions without the cold blue cast common to dark themes.

### Wake Forest: Reynolda Light

A paper-and-limestone light theme with deep gold controls and crisp, low-glare syntax contrast.

## Features

- Complete workbench styling: editor, tabs, sidebars, command center, panels, notifications, settings, and Quick Pick
- Carefully differentiated syntax for comments, strings, numbers, types, functions, variables, markup, CSS, JSON, Markdown, diffs, and diagnostics
- Semantic token support for modern TypeScript, JavaScript, C#, Java, Python, Rust, Go, and other language servers
- Bracket-pair guides and colorized bracket support
- Coordinated 16-color integrated terminal palette
- Git decorations, merge conflicts, inline diffs, testing, debugging, notebooks, and charts
- Visible focus rings and readable selection states

## Install the local VSIX

```bash
code --install-extension wake-forest-theme-1.0.0.vsix
```

Then open the Command Palette (`Cmd+Shift+P`), choose **Preferences: Color Theme**, and select either Wake Forest theme.

## Recommended optional settings

The theme works without custom settings. These settings showcase its bracket and semantic colors:

```json
{
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "editor.semanticHighlighting.enabled": true
}
```

## Development

Press `F5` from this folder in VS Code to launch an Extension Development Host. Package a release with:

```bash
npx @vscode/vsce package
```

## Disclaimer

This community project is not affiliated with, endorsed by, or sponsored by Wake Forest University. Wake Forest University and Demon Deacons names and related marks belong to their respective owner. No official university logo is included.

## License

MIT

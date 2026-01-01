# FAQ

Frequently asked questions about Initiative.

## General Questions

### What is initiative?

**initiative** is a terminal-based application for managing **Dungeon & Dragons** encounters. It helps track initiative order, character health, and turn management.

### What platforms does it support?

- Linux (x86_64, ARM64)
- macOS (Intel, Apple Silicon)
- Windows (x86_64)

### Do I need to install anything else?

No, it's a single binary with no external dependencies. However, you can bring your own game files and sources.

## Usage Questions

### How do I start a new encounter?

1. Run `initiative`
2. Add characters by switching to the `Party` tab
3. Once you've added your characters, go back to the `Encounter` tab
4. Add your characters and monsters by providing the nescessary information and looking at the keybind help at the bottom.

### Can I save my encounters?

No, encounter data isn't save yet. Character data is automatically saved in `~/.config/initiative/game.yaml` or in the game file provided with the `-g` or `--game` flag. Note that characters are saved when the program quits.

## Technical Questions

### What file format does it use?

Game data is saved as YAML files in `~/.config/initiative/game.yaml` or in a custom location specified with the `--game` flag.

### Can I import existing character data?

No, characters must be entered manually through the interface.

### Does it work offline?

Yes, no internet connection required.

### Can multiple people use the same file?

Game files are designed for single-user access. For shared use, manually copy files between users.

## Troubleshooting

### The interface looks garbled

This usually indicates terminal compatibility issues:

1. Ensure your terminal supports Unicode and color
2. Try resizing your terminal window
3. Check [Terminal Requirements](Configuration#terminal-requirements)

### Keyboard shortcuts don't work

1. Verify your terminal isn't intercepting the keys
2. Try alternative shortcuts (e.g., `Esc` instead of `q`)
3. See [Troubleshooting Shortcuts](Keyboard-Shortcuts#troubleshooting-shortcuts)

## Feature Questions

### Can I track conditions and status effects?

No, but it's on the [roadmap](Roadmap).

### Does it support custom dice rolling?

No, but it's on the [roadmap](Roadmap). Use external dice tools for now.

### Can I customize the interface?

No, but themes may be added in future versions.

### Does it support different game systems?

Yes, any system with initiative-based turns, numeric health, and character encounters.

## Data Questions

### Where are my files stored?

Game data is saved to:

- `~/.config/initiative/game.yaml` (default)
- Path when using `-g` or `--game` flag

### Can I edit save files manually?

Yes! Save files are YAML format and can be edited with any text editor.

### Can I backup my data?

Simply copy your `.yaml` files to backup locations. They're plain text files that work across platforms.

### Is my data secure?

All data is stored locally on your machine. initiative doesn't transmit any data over the network, and any integration in the future to do that will be opt-in (such as sending messages to your Discord server).

## Getting Help

### Where can I get support?

- Check this FAQ for common issues
- Browse [existing issues](https://github.com/joelzwarrington/initiative/issues) for workarounds and solutions
- [Report bugs](https://github.com/joelzwarrington/initiative/issues/new?template=bug_report.yml) on GitHub
- Review [Documentation](Home) for detailed guides

### How do I report a bug?

1. Check [existing issues](https://github.com/joelzwarrington/initiative/issues)
2. If not found, [create a new bug report](https://github.com/joelzwarrington/initiative/issues/new?template=bug_report.yml)
3. Include:
   - Your operating system
   - Terminal application
   - Steps to reproduce
   - Expected vs actual behavior

### Can I request features?

Yes! [Start a discussion](https://github.com/joelzwarrington/initiative/discussions) with:

- Description of the feature
- Use case or problem it solves
- Any implementation ideas

### How can I contribute?

See the [CONTRIBUTING.md](https://github.com/joelzwarrington/initiative/blob/main/CONTRIBUTING.md) guide for information on:

- Code contributions
- Documentation improvements
- Testing and bug reports
- Feature suggestions

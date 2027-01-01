# pseudocode-and-flowchart-maker

[![Release](https://img.shields.io/badge/release-v1.0.0-38BDF8?style=flat-square)](https://github.com/renartacayle/pseudocode-and-flowchart-maker/releases/tag/v1.0.0)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Cross-language reverse-documentation CLI tool (`ui_reverse_doc.py`) that parses existing source files and generates **international-style pseudocode** plus **Mermaid & HTML flowcharts**.

## Supported Languages (9)
`Python` · `JavaScript` · `Java` · `C` · `C++` · `C#` · `PHP` · `Go` · `Rust`

## Quick Start

```bash
git clone https://github.com/renartacayle/pseudocode-and-flowchart-maker.git
cd pseudocode-and-flowchart-maker
python3 ui_reverse_doc.py
```

Follow the interactive prompt to select the target language and input source file.

## Technical Note
Parsing uses cross-language keyword heuristics (I/O, control flow, loops, functions) rather than a full compiler AST. It is designed for rapid documentation and study aids.

## License

MIT — see [LICENSE](LICENSE).

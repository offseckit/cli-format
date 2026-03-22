# >_ osk format

**Format and beautify terminal output with styled window frames, ANSI color support, and clean text export from your terminal.**

Part of [OffSecKit](https://offseckit.com) | [Browser version](https://offseckit.com/tools/cli-format) | [Unified CLI](https://github.com/offseckit/osk)

## Install

```bash
pip install offseckit
```

## Usage

```bash
# Render terminal output with a styled window frame
nmap -sV 10.10.10.10 | osk format render

# Render from a file with a custom title
osk format render -f output.txt --title "Nmap Scan Results"

# Add line numbers
cat output.log | osk format render -n --title "Server Logs"

# Strip ANSI escape codes for clean text
cat colored-output.log | osk format strip

# Get stats about terminal output
cat output.log | osk format stats --json
```

## Related

- [Unified CLI](https://github.com/offseckit/osk) — all OffSecKit tools in one CLI
- [Browser version](https://offseckit.com/tools/cli-format) — terminal screenshot generator in your browser
- [CLI Output Formatter Guide](https://offseckit.com/blog/cli-output-formatter-guide) — blog post with tips and examples

## License

MIT

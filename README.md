# SignCheck CLI

A command-line tool for decoding macOS code signing flags from decimal values.

## Description

SignCheck CLI takes a decimal number as input and displays which code signing flags are enabled. This is useful for analyzing code signature status values returned by macOS security APIs.

## Building

```bash
go build -o signcheck main.go
```

## Usage

```bash
./signcheck <decimal_number>
```

### Example

```bash
./signcheck 536936513
```

Output:
```
Flag                     Is Enabled
CS_VALID                 true
CS_SIGNED                true
CS_RUNTIME               true
CS_HARD                  true
...
```

## Code Signing Flags

The tool recognizes all standard macOS code signing flags including:

- **CS_VALID**: Signature is valid
- **CS_ADHOC**: Ad-hoc signed (no identity)
- **CS_SIGNED**: Code is signed
- **CS_HARD**: Enforce code signing
- **CS_KILL**: Kill process if signature becomes invalid
- **CS_RUNTIME**: Hardened runtime enabled
- **CS_PLATFORM_BINARY**: Platform binary

And many others. See `main.go` for the complete list.

## Help

```bash
./signcheck -help
```

## License

MIT

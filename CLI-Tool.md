Cryptmoji also has a custom CLI Tool that uses Typer and Rich.

## Usage

To know about the exact usage, run:
```sh
cryptmoji --help
```

### Encryption
To encrypt, run:

```sh
cryptmoji encrypt
```

For example:

```sh
$ cryptmoji encrypt "Hello World"
Key (optional):
🌾🍛🍢🍢🍥🌕🌉🍭🍥🍨🍢🍚🌊
```

### Decryption

To decrypt, run:

```sh
cryptmoji decrypt
```

For example:

```sh
$ cryptmoji decrypt "🌾🍛🍢🍢🍥🌕🌉🍭🍥🍨🍢🍚🌊"
Key (optional):
Hello World
```

___

> NOTE: As you can see, the tool prompts for a key. This key is completely optional and can be left blank. If a value if given, the key is used in the cipher to generate a more-scrambled result.
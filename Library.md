# Library

Cryptmoji can be imported into your Python code for encoding and decoding purposes.

## `encrypt()`

### Without a key

To encrypt without a key, simply pass the string into the function

```python
from cryptmoji import encrypt

text = "Hello, world!"
encrypted = encrypt(text)
print(encrypted)
# 🌾🍛🍢🍢🍥🌕🌉🍭🍥🍨🍢🍚🌊
```

### With a key

To encrypt with a key, you can use the keyword-only argument

```python
from cryptmoji import encrypt

text = "Hello, world!"
key = "random_key"
encrypted = encrypt(text, key=key)
print(encrypted)
# 🎽🏉🏭🏣🏴🎐🍵🐀🏧🐉🏴🏈🎆
```

## `decrypt()`

### Without a key

To decrypt without a key, simply pass the string into the function

```python
from cryptmoji import decrypt

text = "🌾🍛🍢🍢🍥🌕🌉🍭🍥🍨🍢🍚🌊"
decrypted = decrypt(encrypted)
print(decrypted)
# Hello, world!
```

### With a key

To decrypt with a key, you can use the keyword-only argument

```python
from cryptmoji import decrypt

text = "🎽🏉🏭🏣🏴🎐🍵🐀🏧🐉🏴🏈🎆"
key = "random_key"
decrypted = decrypt(encrypted, key=key)
print(decrypted)
# Hello, world!
```
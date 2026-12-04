# Rene's Secret Box 

This box has two encrypted levels. Run it to see the hints and locked messages.

## Build and run from GitHub

```sh
docker build -t mybox 'https://github.com/Rene-Garcia93/secret-box.git#main'
docker run --rm mybox
```
## Prove a break

After finding a flag, compute its SHA-256 hash:


```sh

printf '%s' 'FLAG{your-found-flag}' | sha256sum```

Open an Issue on this repository with the hash and the level you broke. Do not post the flag itself

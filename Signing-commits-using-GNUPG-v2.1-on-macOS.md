1. Install `gnupg21`

    ```bash
    $ brew install gnupg21
    ```

2. Install `pinentry-mac`

    ```bash
    $ brew install pinentry-mac
    ```

3. Configure `gpg` to use `pinentry` GUI and keychain

    Edit `~/.gnupg/gpg-agent.conf`:

    ```sh
    use-standard-socket

    pinentry-program /usr/local/bin/pinentry-mac
    ```


4. Prepare your key

    - Create a new key

        ```bash
        $ gpg2 --gen-key
        ```

    - Import an existing key
    
        ```bash
        $ gpg2 --import /path/to/secret.key
        $ gpg2 --import-ownertrust /path/to/ownertrust
        ```

5. Get your key ID
    
    ```bash
    $ gpg2 --list-secret-keys --keyid-format LONG
    
    /Users/cyhsutw/.gnupg/pubring.kbx
    ---------------------------------
    pub   rsa4096/<key-id> 2016-09-05 [SC]
    uid                 [ unknown] Cheng-Yu Hsu (cyhsutw) <m@cyhsu.me>
    sub   rsa4096/<subkey-id> 2016-09-05 [E]
    ```

6. Configure Git

    ```bash
    $ git config --global user.signingkey <key-id> # specify signing key
    $ git config --global gpg.program `which gpg2` # use gpg2 instead gpg
    $ git config --global commit.gpgsign true      # always sign commit
    ```


## Snippets

### Export Keys

```bash
$ gpg2 -a --export-secret-keys m@cyhsu.me > /path/to/secret.key
$ gpg2 --export-ownertrust m@cyhsu.me > /path/to/ownertrust
```

### Import Keys

```bash
$ gpg --import /path/to/secret.key
$ gpg --import-ownertrust /path/to/ownertrust
```

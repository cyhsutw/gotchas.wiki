1. Install `gnupg21`

    ```bash
    $ brew install gnupg21
    ```

2. Restart GPG Agent

    ```bash
    $ killall gpg-agent # kill if needed
    $ gpg-agent --daemon
    ```

3. Prepare your key

    - Create a new key

        ```bash
        $ gpg2 --gen-key
        ```

    - Import an existing key
    
        ```bash
        $ gpg2 --import /path/to/secret.key
        ```

4. Get your key ID
    
    ```bash
    $ gpg2 --list-secret-keys --keyid-format LONG
    
    /Users/cyhsutw/.gnupg/pubring.kbx
    ---------------------------------
    pub   rsa4096/<key-id> 2016-09-05 [SC]
    uid                 [ unknown] Cheng-Yu Hsu (cyhsutw) <m@cyhsu.me>
    sub   rsa4096/<subkey-id> 2016-09-05 [E]
    ```

5. Configure Git

    ```bash
    $ git config --global user.signingkey <key-id> # specify signing key
    $ git config --global gpg.program `which gpg2` # use gpg2 instead gpg
    $ git config --global commit.gpgsign true      # always sign commit
    ```

## Caveats

#### Problem:

```bash
$ git commit
error: gpg failed to sign the data
fatal: failed to write commit object
```

#### Solution

```bash
$ killall gpg-agent # kill if needed
$ gpg-agent --daemon
```



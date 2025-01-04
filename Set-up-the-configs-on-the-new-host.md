Fire up setup script:

```shell
INIT_GIST_URL="https://gist.githubusercontent.com/lytvynda/e246473074180e7ea1fb6e37e71fe3b2/raw/543ff6844a8f628f320cdf04e81e1bfbe8ab4278/setup-dotfiles.sh"
curl $INIT_GIST_URL | /bin/bash
```

It clones this repository as a bare repository into _~/.cfg_ and places all dotfiles in their respective locations. If any existing files conflict, they will be backed up in a separate folder.
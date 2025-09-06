If you can not install [ELPA](https://elpa.gnu.org/) packages due to "Failed to verify signature" error, you may need to import the `package-keyring.gpg`:

```
mkdir -p ~/.config/emacs/elpa/gnupg
gpg --homedir ~/.config/emacs/elpa/gnupg --import /nix/store/50aizs3yxni5y887s2myffza808bra76-emacs-30.2/share/emacs/30.2/etc/package-keyring.gpg
emacs
```

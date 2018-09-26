**Do not install the "Haskell Platform" - it is outdated and not at all a helpful start**

First, install Stack:

* Linux/MacOS (it is available from apt/brew/etc. if you prefer, but these are sometimes very old)
    1. Install [Nix](https://nixos.org/nix/): `curl https://nixos.org/nix/install | sh && . $HOME/.nix-profile/etc/profile.d/nix.sh`
    2. Install Stack: `nix-env -i stack`

* Windows (NB. sometimes Stack fails when installing packages on Windows, just re-run it - see [issue](https://github.com/commercialhaskell/stack/issues/2617) for details)
    1. Install [Scoop](http://scoop.sh/): (in PowerShell) `iex (new-object net.webclient).downloadstring('https://get.scoop.sh')`
    2. Install Stack: `scoop install stack`
    3. Add `%USERPROFILE%\AppData\Roaming\local\bin` to your system `PATH` environment variable (NB. in Win10 hit windows key then type `Edit environment variables for your account`)

Then, get set up:

1. Make absolutely sure stack is up to date: `stack update`
2. Setup Haskell: `stack setup` (this takes a while, so go and make some coffee!)
3. Validate that GHCi works: `stack ghci`, then `:quit` to leave
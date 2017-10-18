Editors may need dependencies, so install via `stack install PACKAGE` where package might be one or more of:
* `ghc-mod` or `hsdev` (both backends, so you likely only need one of these, prefer `ghc-mod`)
* `hlint`
* `hindent`
* `stylish-haskell`
* `hoogle`

Then, based on the editor you want to use, do the following:
* Atom: install plugins:
    * `language-haskell`
    * `haskell-ghc-mod`
    * `ide-haskell`
    * `autocomplete-haskell`
* VSCode: install plugin `haskelly`
* Sublime: install plugin `SublimeHaskell`
* IntelliJ: install plugin `HaskForce`
* (Neo)Vim: `curl -L https://git.io/haskell-vim-now | bash` (overwrites your custom .vimrc and takes approx. 1 million years to complete...)
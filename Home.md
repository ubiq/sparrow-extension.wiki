Forked from: https://github.com/MetaMask/metamask-extension

## Changes

* Remove analytics
* Remove unused networks
* Removed lots of menu items like Swap, Buy
* Rebranded for Ubiq. Ubiq default network.

## Merging from upstream

Add upstream (just done once):
```
git remote add upstream https://github.com/MetaMask/metamask-extension.git
```

Run:
```
git fetch upstream
git merge upstream/develop
```

Fix merge conflicts.

At a minimum, run:
```
nvm use
yarn setup
yarn lint
yarn lavamoat:auto
```

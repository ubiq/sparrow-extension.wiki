Forked from: https://github.com/MetaMask/metamask-extension

## Changes

* Remove analytics
* TODO: Remove unused networks
* Removed lots of menu items like Swap, Buy
* TODO: Rebranded for Ubiq.

## Building

* Build the project using `yarn build:prod`. `yarn dist` uses LavaMoat - need to work out how to incorporate package changes to make this work.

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
yarn lavamoat:auto
```

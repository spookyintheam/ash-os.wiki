Ash OS uses the standard `arch-install-scripts` for building the ISO. You need to run an Arch Linux based distribution to be able to build this project. 

## Prerequisites

The repository uses some submodules for [lunarvim](https://github.com/lunarvim/lunarvim). To clone this repository, run: 
```
git clone --recurse-submodules https://github.com/ghostx31/ash-os
```

To be able to build the ISO, you firstly need to add the `chaotic-aur` repository in your system. You need to follow the instructions on [Chaotic AUR's website](https://aur.chaotic.cx/) to add it to your repository list. 

Once it's added, you need to first install the `just` package using `pacman`. 

Now install the other required packages by running the command `just install`. You are now ready to build the ISO. 

## Adding the local repository correctly

The build system also utilizes a local repository to install some packages like `heroic-games-launcher-bin` which are not available in either Arch Linux's official repositories or in Chaotic AUR as well. It also hosts two of our own packages `ash-calamares-config` and the Calamares installer framework, which are used to install the distribution on the system. 

To add the local repository, you first need to edit the `archiso/pacman.conf`. 
- Find the header which says `[custom]`. In this, you need to edit the `Server` setting and replace it with the location of the cloned repository on your system in the format `file://$(pwd)/local-repo/local/repo`. Replace `$(pwd)` with the local location of your cloned repository. 
- Now, remove all db files from `local-repo/local/repo`. Then re-add the custom db files using the command, `repo-add local-repo/local/repo/custom.db.tar.gz local-repo/local/repo/*.pkg.tar.zst`. 

This should set up the local repository. 

## Building the ISO 
- The ISO can be built by running `just build`. This creates an ISO in the `out/` directory. 
- Building the ISO also creates residual files. To clean them, run `just clean`. 
- To run the ISO, use the command `just run`. 

### Setting up Git LFS

Since GitHub only allows for objects up to 100 MB to be pushed, this repository uses Git LFS to save such blobs. To set up Git LFS, make sure to install all dependencies of this project using `just install`. Once done, from the root of the repository, run `git lfs install`. This should set up Git LFS for your system. 
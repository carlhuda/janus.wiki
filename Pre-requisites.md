# Pre-requisites

The distribution is designed to work with ViM >= 7.3.

The distribution also require `ack`, `pep8`, `ctags`, `ruby` and `rake`,
for the most comfortable experience, use the gui version of ViM. Linux
users should install `gvim`, OSX users should install
[MacVim](http://code.google.com/p/macvim/).

The recommended way of installing MacVim is using
[Homebrew](http://mxcl.github.com/homebrew/), but before installing
MacVim you need to use system-wide ruby, if you're using **rvm** `rvm
use system` switches to system ruby, if you're using **rbenv** `rbenv
shell system` switches to system ruby.

```bash
$ rvm use system         # If you use rvm
$ rbenv shell system     # If you use rbenv
$ brew install macvim
```

If you don't use Homebrew, you can still download it
[here](https://github.com/b4winckler/macvim/downloads).


## Linux

### Ubuntu

```bash
$ sudo apt-get install ruby-dev rake exuberant-ctags ack-grep pep8
```

### OpenSuSe

```bash
$ sudo zypper install ruby rubygems rubygem-rake ctags
```

### ArchLinux

```bash
$ sudo pacman -S gvim ctags ruby ack
```

You also need to install
[__pep8__](https://aur.archlinux.org/packages.php?ID=30140) from AUR.

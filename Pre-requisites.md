# Pre-requisites

The distribution is designed to work with Vim >= 7.3.

The distribution also require `ack`, `ctags`, `git`, `ruby` and `rake`,
for the most comfortable experience, use the GUI version of Vim. Linux
users should install `gvim`, OSX users should install
[MacVim](http://code.google.com/p/macvim/), the recommended way of
installing MacVim is using
[Homebrew](http://mxcl.github.com/homebrew/), but before installing
MacVim you need to use system-wide Python (If you are using python that
is):

* If you're using **pythonbrew**: do `pythonbrew off`

```bash
$ brew install macvim
```

If you don't use Homebrew, you can still download it
[here](https://github.com/b4winckler/macvim/downloads).

## Linux

### Ubuntu

```bash
$ sudo apt-get install ruby-dev rake exuberant-ctags ack-grep libopenssl-ruby
```

### OpenSuSe

```bash
$ sudo zypper install ruby rubygems rubygem-rake ctags
```

### ArchLinux

```bash
$ sudo pacman -S gvim ctags ruby ack
```

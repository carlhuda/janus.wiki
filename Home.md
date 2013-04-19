# Getting started

## Installation

- Please make sure all [[Pre-requisites]] are met before continuing
- Please use our automatic installer. It checks your home directory for the presence of .vim .vimrc and .gvimrc files. If they exist, it adds `.old` to the file names, then clones `janus` and runs rake from withinn the Janus folder.

```bash
$ curl -Lo- http://bit.ly/janus-bootstrap | bash
```

- If you want to customize Janus, you might want to read the [[Customization]] page.

## Using

### Rvm

If you're using RVM, then please follow the [[Rvm]] wiki page

## Where's the Rakefile branch?

The Rakefile branch is obsolete for more than a year now and it's time for it to die, if you really need that branch, the head commit was 9a1973e580c75cec28f09471a11e55a8d3e2bc9f
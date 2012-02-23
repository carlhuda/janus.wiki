As of 02/22/2012, Janus ships with a basic statusline.  The statusline can be customized in your ~/.vimrc.after.

Adding Git info with Fugitive:  
```vimml
if janus#is_plugin_enabled('fugitive')  
  set statusline+=%{fugitive#statusline()}  
endif  
```

Adding Syntastic warnings:  
```vimml
if janus#is_plugin_enabled('syntastic')
  set statusline+=%#warningmsg#
  set statusline+=%{SyntasticStatuslineFlag()}
  set statusline+=%*
endif
```
### More Resources:
- [Vim pr0n: Making statuslines that own](http://got-ravings.blogspot.com/2008/08/vim-pr0n-making-statuslines-that-own.html)  
- [vim-powerline](https://github.com/Lokaltog/vim-powerline)

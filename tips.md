### Layers

#### ycmd

YouCompleteMe is such a huge vim plugin that sometimes you have to compile it manually when the auto-installation fails.
- Enter `~/.vim/plugged/YouCompleteMe`category.
- Run `git submodule update --init --recursive`.
- Run `./install.py --clang-completer`.
- Wait with patience.

#### fzf
If you want to let fzf search hidden files, please see [here](https://github.com/junegunn/fzf/issues/634).


### macOS

- [Enable italic fonts in iTerm2, tmux and vim](https://alexpearce.me/2014/05/italics-in-iterm2-vim-tmux/#tmux-21-and-above)

    If you encounter the error below, refer to [tic doesn't read from STDIN and segfaults when adding terminfo to support italics in tmux](http://apple.stackexchange.com/questions/249307/tic-doesnt-read-from-stdin-and-segfaults-when-adding-terminfo-to-support-italic/249385)

    >tic: Can't open -

- [background color in vim colorscheme doesn't work properly in tmux](http://stackoverflow.com/questions/6427650/vim-in-tmux-background-color-changes-when-paging/15095377#15095377)

### Linux

- [Building Vim from source](https://github.com/Valloric/YouCompleteMe/wiki/Building-Vim-from-source)

### Windows

- [How to get gvim to start maximised in Windows?](http://vi.stackexchange.com/questions/1937/how-do-i-get-gvim-to-start-maximised-in-windows)

  ```vim
  " Put this line into UserConfig()
  autocmd GUIEnter * simalt ~x
  ```
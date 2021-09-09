### macOS

- [Enable italic fonts in iTerm2, tmux and vim](https://alexpearce.me/2014/05/italics-in-iterm2-vim-tmux/#tmux-21-and-above)

    If you run into the error:

    ```
    tic: Can't open -
    ```

    Refer to [tic doesn't read from STDIN and segfaults when adding terminfo to support italics in tmux](http://apple.stackexchange.com/questions/249307/tic-doesnt-read-from-stdin-and-segfaults-when-adding-terminfo-to-support-italic/249385)

- guifont

  Source Code Pro Light suits MacVim better.

  ```vim
  set guifont=Source\ Code\ Pro\ Light:h13
  ```


### Linux

- [Building Vim from source](https://github.com/Valloric/YouCompleteMe/wiki/Building-Vim-from-source)

### Windows

- [How to get gvim to start maximised in Windows?](http://vi.stackexchange.com/questions/1937/how-do-i-get-gvim-to-start-maximised-in-windows)

  ```vim
  " Put this line into UserConfig()
  autocmd GUIEnter * simalt ~x
  ```

### General

- [Profiling and Optimizing Vim](https://www.reddit.com/r/vim/comments/7czgrd/profiling_and_optimizing_vim/)
  - [vim-plug, CursorHold and on-demand loading](https://www.reddit.com/r/vim/comments/7datnj/vimplug_cursorhold_and_ondemand_loading/)

- [Is there any way to make :noh run after a couple seconds by itself?](https://www.reddit.com/r/vim/comments/7ox2ty/is_there_any_way_to_make_noh_run_after_a_couple/)

#### fzf

If you want to let fzf search hidden files, please see [here](https://github.com/junegunn/fzf/issues/634).

#### Programming fonts

- [source-code-pro](https://github.com/adobe-fonts/source-code-pro)
- [Iosevka](https://github.com/be5invis/Iosevka)
- [FiraCode](https://github.com/tonsky/FiraCode)
- [fantasque-sans](https://github.com/belluzj/fantasque-sans)

- https://www.google.com/get/noto/#serif-lgc

#### Nerd fonts

It's neccessary for [vim-devicons](https://github.com/ryanoasis/vim-devicons).

```bash
brew cask install font-dejavusansmono-nerd-font
brew cask install font-fantasque-sans-mono
brew cask install font-fira-code
brew cask install font-firacode-nerd-font
brew cask install font-firacode-nerd-font-mono
brew cask install font-iosevka
brew cask install font-iosevka-nerd-font
brew cask install font-sourcecodepro-nerd-font
```

- https://github.com/Homebrew/homebrew-cask-fonts

##### Install a nerd font on Ubuntu

1. Download a Nerd Font from [nerdfonts.com](http://nerdfonts.com/)

2. Unzip and copy to `~/.fonts`

3. Run the command `fc-cache -fv` to manually rebuild the font cache

- https://gist.github.com/matthewjberger/7dd7e079f282f8138a9dc3b045ebefa0

Refer to:

- [ProgrammingFonts](https://github.com/ProgrammingFonts/ProgrammingFonts)
- https://www.reddit.com/r/vim/comments/959nh0/your_favourable_font/

### Firejail configuration (security sandboxing)

[firecfg](https://github.com/netblue30/firejail/blob/master/src/firecfg/firecfg.config) does not by default handle Vim, yet Firejail includes a Vim profile. At present Firejail must be explicitly enabled for vim either by a manual symbolic link in `/usr/local/bin` for systemwide use or `~/bin` for user use:
```bash
# Systemwide
$ ln -s /usr/bin/firejail /usr/local/bin/vim
$ ln -s /usr/bin/firejail /usr/local/bin/vim.gtk3
# Or Per user
$ ln -s /usr/bin/firejail ~/bin/vim
$ ln -s /usr/bin/firejail ~/bin/vim.gtk3
```

The Firejail configuration in `disable-common.vim` included by vim.profile includes the following:
```
# Initialization files that allow arbitrary command execution
read-only ${HOME}/.vim
read-only ${HOME}/.viminfo
read-only ${HOME}/.vimrc
```

We must do a few things to allow vim to function, either disable Vim from writing to those files/folders and/or use some combination of `ignore read-only` and `read-write` in `vim.local`.

In systemwide or user `vimrc.local` (`/etc/vim/vimrc.local` or `~/.vim/vimrc.local`):
```vimrc
"Disable vim from writing to .viminfo
set viminfo=
```

In systemwide or user `vim.local` (`/etc/firejail/vim.local` or `~/.config/firejail/vim.local`):
```
# This is a minimal set of directories space-vim needs write access to for operation and must be set in this order.
# info.vim and tags cache folders, and plugin downloads folder (assuming space-vim install is to ~/.vim):
read-only ${HOME}/.vim
read-write ${HOME}/.vim/core/autoload/spacevim
read-write ${HOME}/.vim/core/doc
read-write ${HOME}/.vim/plugged
ignore read-only ${HOME}/.vim

# Alternatively to the minimalist configuration above, you may set the entire ~/.vim folder to read-write:
read-write ${HOME}/.vim
ignore read-only ${HOME}/.vim

# Disallow edits to ${HOME} according to your security preferences:
read-only ${HOME}/Documents
read-only ${HOME}/Downloads
read-only ${HOME}/.config

# Normally Firejail will disallow write access much of ${HOME}.
# You may allow edits explicitly to where you do your development:
read-write ${HOME}/dev
```

Finally, if you wish to use Vim to edit files that are blocked by the sandbox, I suggest a script named `~/bin/vim-unsandboxed` which loads Vim outside of Firejail using the systemwide vimrc configuration (not space-vim or any plugins with possible security vulnerabilities):
```bash
#!/usr/bin/env bash
/usr/bin/vim -u /etc/vim/vimrc $@
```

Firejail at present [does not include a profile for Neovim](https://github.com/netblue30/firejail/issues/1139).
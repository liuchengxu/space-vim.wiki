### Windows

1. [Download git](https://git-scm.com/download/win)

2. [Download Vim](https://github.com/vim/vim-win32-installer/releases)

3. Download [vim-plug](https://github.com/junegunn/vim-plug#installation):

    **windows (PowerShell)**

    ```powershell
    md ~\.vim\autoload
    $uri = 'https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
    (New-Object Net.WebClient).DownloadFile(
      $uri,
      $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath(
        "~\.vim\autoload\plug.vim"
      )
    )
    ```

4. Enter your home directory, Open *Git Bash* by right-clicking and choosing the option `Git Bash Here`.

    Run the following commands to download space-vim and make a symlink.

    ```bash
    $ git clone https://github.com/liuchengxu/space-vim.git ~/.space-vim
    $ ln -s ~/.space-vim/init.vim ~/.vimrc
    $ cp ~/.space-vim/init.spacevim ~/.spacevim
    ```

5. Open GVim, it should install the plugins automaticaly.
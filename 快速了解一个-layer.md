在启用一个 layer 之前, 您最好先到该 layer 的所在目录查看 README, 简要了解其主要功能，快捷键设定等。

首次启用 layer 时，记得执行 `:PlugInstall` 来安装相关插件使其生效。

### ycmd

ycmd layer 实际为 [YouCompleteMe](https://github.com/Valloric/YouCompleteMe), 安装会需要 cmake, clang 等，首次安装时需要下载的东西比较多，自动安装或许会遇到网络等问题，这时便需要手动安装：

1. 进入 `~/.vim/plugged/YouCompleteMe` 目录.
2. 执行 `git submodule update --init --recursive`.
3. 执行 `./install.py --clang-completer` 进行安装.
4. 耐心等待.

### auto-completion

如果 ycmd 还未安装好，可以选择 auto-completion layer 进行自动补全, 它使用的是 [neocomplete](https://github.com/Shougo/neocomplete.vim) 插件。虽然没有 ycmd 强大，但是也很实用。

如果 ycmd 已经启用，auto-completion 就不必开启了，因为 ycmd 比 auto-completion 更加强大。

### syntax-checking

语法检查使用的是 ale 或 syntastic, vim8 则启用 ale, 否则使用 syntastic. 

启用语法检查时记得需要安装相关的 linter. 具体可到 [ale 主页](https://github.com/w0rp/ale) 查看.

### emoji

emoji 的补全只在 markdown 中有效，因为 vim 只能有一个补全函数。启用 emoji 补全后，ycmd 等补全便会失效。

emoji 的补全使用 <kbd>Ctrl x</kbd> <kbd>Ctrl u</kbd> 进行触发。

### fzf

默认情况下，fzf 并不包括对于隐藏文件的搜索, 需要自定义 `$FZF_DEFAULT_COMMAND` 或 `$FZF_CTRL_T_COMMAND`，参见[这里](https://github.com/junegunn/fzf/issues/634).
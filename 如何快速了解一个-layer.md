在启用一个 layer, 您最好先到该 layer 的所在目录查看 README, 简要了解其主要功能，快捷键设定等。

首次启用 layer 时，记得执行 `:PlugInstall` 来安装相关插件使其生效。

### ycmd

ycmd layer 实际为 YouCompleteMe, 会需要 cmake, clang 等。自动安装或许会遇到网络等问题，这时便需要自行安装：

1. 进入 `~/.vim/plugged/YouCompleteMe` 目录.
2. 执行 `./install.py --clang-completer` 进行安装。 

### emoji

emoji 的补全只在 markdown 中有效，因为 vim 只能有一个补全函数。启用 emoji 补全后，ycmd 等补全便会失效。

emoji 的补全使用 <kbd>Ctrl x</kbd> <kbd>Ctrl u</kbd> 进行触发。
以 `+lang` 下添加一个针对 Elixir 语言的 layer: elixir 为例:

1. 在 `+lang` 目录下新建一个子目录 `elixir`.
2. 在 `+lang/elixir` 下新建 3 个文件: README.md, config.vim, packages.vim.
   - README.md

     具体可参考现有的 layer README, 大致格式如下:
     ```md
     # Elixir layer
     
     ## Table of Contents
     
     ## Install

     ## Key Bindings
     ```
  
   - config.vim

     针对该 layer 的一些配置，包括其涉及的插件配置与自身的一些设置，比如缩进方式，tab大小等等。

     针对特定语言的 layer 在设置快捷键时，使用 `autocmd FileType ` 进行设置，可参考 python layer.

   - packages.vim

     支持该 layer 的一些插件，因为使用 vim-plug 作为插件管理器，所以遵循 plug 的格式，仅有一点不同，需要将 `Plug` 换为 `MP` (MyPlugin), 因为需要做一些过滤处理，比如:
     ```vim
     " Plug 'liuchengxu/space-vim-dark', Plug -> MP
     MP 'liuchengxu/space-vim-dark'
     ```

可选：可以在该 layer 下添加 `img` 放置使用 layer 时的运行截图。

在本地基本测试后，即可发 PR 了~~~.
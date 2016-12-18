以新增 elixir layer 为例:

1. 保证 layer 的结构正确. elixir 属于编程语言一类, 应当属于 `+lang` topic, 故 elixir 目录应当放置在 `layers/+lang/` 目录下。elixir 目录下至少应配备 `README.md`, `config.vim` 与 `packages.vim`. 在 space-vim 中，包含了这 3 个文件即可认为是一个 layer.

2. 在 `.spacevim` 中启用 layer:

   ```vim
   function! UserInit()
      Layer 'elixir'
   endfunction
   ```

3. 安装所需插件

   * `SPC f R`, 或者 `:so $MYVIMRC`, 或者直接退出再打开 vim, 重新加载 .vimrc。
   * 执行 `:PlugInstall` 安装插件。 

4. 打开相应的文件, 测试该 layer 的配置是否生效，比如缩进, tab 大小, 快捷键设置等。
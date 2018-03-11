<img width="400px" src="https://raw.githubusercontent.com/liuchengxu/img/master/space-vim/bootstrap.png">

A common space-vim user should pay attention to the following points:

- `Layers()`
  
  ```vim
  function! Layers()
      Layer 'python'
  endfunction
  ```
  
  Enable the existing layers in space-vim and exclude the partial plugins in a certian Layer. 

  If you want to enable ycmd Layer, don't forget to compile YouCompleteMe to get it work.

  ⚠️ `Layers()` has been deprecated since [0.7.0](https://github.com/liuchengxu/space-vim/blob/master/CHANGELOG.md#070---20180111). Please use `g:spacevim_layers` instead. See *removed* section in the [CHANGELOG.md](https://github.com/liuchengxu/space-vim/blob/master/CHANGELOG.md#070---20180111).

- `UserInit()`

  ```vim
  function! UserInit()
      Plug 'junegunn/seoul256.vim'
  endfunction
  ```
  Add private plugins.

- `UserConfig()`

  ```vim
  function! UserConfig()
      color seoul256
  endfunction
  ```
  Override the default settings in space-vim.
  
  

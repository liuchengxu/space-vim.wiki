<img width="400px" src="https://github.com/liuchengxu/space-vim/blob/master/docs/img/bootstrap.png?raw=true">

For a common space-vim user should pay attention to the following points:

- `Layers()`
  
  ```vim
  function! Layers()
      Layer 'python'
  endfunction
  ```
  
  Enable the existing layers in space-vim and exclude the partial plugins in a certian Layer. 

  If you want to enable ycmd Layer, don't forget to compile YouCompleteMe to get it work.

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
  
  

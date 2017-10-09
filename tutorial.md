#### line number
Turn the relative line number off:

```vim
set norelativenumber
```

### vim-leader-guide

For now, you can simply add [vim-leader-guide](https://github.com/hecal3/vim-leader-guide) on your own:

```vim
function! UserInit()
  Plug 'hecal3/vim-leader-guide'
endfunction
  
function! UserConfig()
  let g:lmap = get(g:, 'lmap', {})
  let g:lmap.a = { 'name': '+applications' }
  call leaderGuide#register_prefix_descriptions("<Space>", "g:lmap")
  nnoremap <silent> <leader> :<c-u>LeaderGuide '<Space>'<CR>
  vnoremap <silent> <leader> :<c-u>LeaderGuideVisual '<Space>'<CR>
endfunction
```
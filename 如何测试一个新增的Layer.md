所有的文件都在 ~/.space-vim/， 其下 layers 的目录有 +lang, +lang 目录下有针对各种编程语言的 layer.

1 把新增的layer复制到+lang下，

2 .spacevim文件下

```
function! UserInit()
      Layer 'elixir'
endfunction
```

3 安装

* 添加后，SPC f R 重新加载 .vimrc, 或者 :so $MYVIMRC。
* 或者直接退出再打开 vim, 再执行 :PlugInstall。 

安装插件就完成 layer 的启用了。
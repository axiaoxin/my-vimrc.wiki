# 安装依赖：

```
sudo apt install ctags
```

# Ctrl-c复制到系统剪贴板：

确认vim的clipboard功能是否可用：

```
vim --version | grep 'clipboard' 
```

如显示为 `-clipboard`表示不可用。 可使用(+)、不可使用(-)

安装vim-gtk3即可支持：

```
sudo apt-get install vim-gtk3
```


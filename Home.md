+ 2.Node.jsをインストール
```
$ nodebrew install-binary latest
Fetching: https://nodejs.org/dist/v7.10.0/node-v7.10.0-darwin-x64.tar.gz
Warning: Failed to create the file
Warning: /Users/yoshimura/.nodebrew/src/v7.10.0/node-v7.10.0-darwin-x64.tar.gz:
Warning:  No such file or directory

curl: (23) Failed writing body (0 != 941)
download failed: https://nodejs.org/dist/v7.10.0/node-v7.10.0-darwin-x64.tar.gz
```
~/.nodebrew/ ディレクトリが存在しないと言われる。

↓

~/.nodebrew/ を作る ( ※本家のREADME参照: https://github.com/hokaccha/nodebrew#install )
```
$ curl -L git.io/nodebrew | perl - setup
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
100 24352  100 24352    0     0   8621      0  0:00:02  0:00:02 --:--:--  8621
Fetching nodebrew...
Installed nodebrew in $HOME/.nodebrew

========================================
Export a path to nodebrew:

export PATH=$HOME/.nodebrew/current/bin:$PATH
========================================
```

説明通りに、 ~/.zshrc(または ~/.bashrc) に下記を追記してパスを通す
```
export PATH=$HOME/.nodebrew/current/bin:$PATH
```

.zshリロード
```
$ zsh
```

再度nodeインストール
```
$ nodebrew install-binary latest
Fetching: https://nodejs.org/dist/v7.10.0/node-v7.10.0-darwin-x64.tar.gz
######################################################################## 100.0%
Installed successfully
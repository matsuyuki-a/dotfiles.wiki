PC環境構築
============
このWikiでは、下記のような環境の構築を行います。

- macOS
- Ubuntu
- Windows + Ubuntu on Windows Subsystem for Linux (WSL2)

**ここに書かれている内容については、内容の一切を保証しません。**

WSLの場合の下準備
---------------------------------
### WSL を WSL2 に変換する
```ps1
PS> wsl -l -v
```
でOSの一覧を表示し、使いたいOSがもしバージョンが1になっていれば、

```ps1
PS> wsl --set-version (変換したいOS) 2
```

で変換する。

### Windows の PATH を除外するようにする
1. `/etc/wsl.conf` を開いて（なければ作る）、下記の内容を書いて保存してください

```
[interop]
appendWindowsPath = false 
```

2. PowerShell を開き、WSLを終了させるコマンドを打ちます
※ `PS>` はプロンプト部分です
```ps1
PS> wsl --shutdown
```

3. WSLを再起動します
```ps1
PS> wsl
```

4. WSLの方のシェルで `$PATH` を確認し、 `/mnt`から始まるパスが巻き込まれていないことを確認します

※これをやらないと node が Windows にもインストールされている場合に anyenv(nodenv)のnodeとWindowsのnodeが競合してとてもめんどくさいことになる

wsl.conf の他の設定は、Microsoft謹製の [Manage and configure Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#set-wsl-launch-settings) というページによくまとまっているので、必要があれば参照してください。

macOSの場合の下準備
---------------------------------
- [iterm2](https://www.iterm2.com/)をインストールしてください。
- [XCode](https://developer.apple.com/jp/xcode/)をインストールしてください。
- iterm2 を開き `xcode-select --install` を入力し、 XCode の CLT をインストールしてください。
- iterm2 で `sudo xcodebuild -license` を入力し、 XCode のライセンスに同意してください。
  - ライセンスが表示されるので、下まで読んで `agree` を入力します。
- [homebrew](https://brew.sh/index_ja.html)をインストールしてください
- [Karabiner-Elements](https://pqrs.org/osx/karabiner/)をインストールしてください。

### macOS の細かい入力オプションの変更
- (トラックパッドを利用する場合) 3本指ドラッグ: 設定→アクセシビリティ→操作→マウスとトラックパッド→トラックパッドオプション 「ドラッグを有効にする」を「3本指のドラッグ」に
- (スクロール方向変更) 設定→トラックパッド→スクロールとズーム→「スクロールの方向:ナチュラル」をOFF
- (macの標準のUSキーボードを利用する場合) 「Karabiner-Elements」で「fn」と「Ctrl」を入れ替える設定にしてください。TODO: XMLインポートできるようにする

### iterm2 の細かい設定
IMEとのコンフリクトを防ぐため、`Preferences` -> `Keys` -> `Key Bindings` で

Ctrl-Shift-:, Ctrl-Shift-J, Ctrl-Shift-K を追加し、この3つを `Do Not Remap Modifiers` に指定

zsh
---------------------
下記をインストールしてください
- zsh (macOSの場合、デフォで `/bin/zsh` が入っているので、新規に入れる必要はない)
- zsh-syntax-highlighting

### ログインシェルをzshに変更

`~/dotfiles/.zshrc` をホームディレクトリにコピーしてください。
その後、次の手順に従い、ログインシェルを変更します。 

- macOSの場合は、システム環境設定からGUIで変更してください。
- Linuxの場合は、下記のようにしてください。 (`/usr/bin/zsh` は zshをインストールしたパスに, `matsuyuki_a` は適宜ユーザ名に読み替えてください。)

``` sh
$ sudo chsh -s /usr/bin/zsh matsuyuki_a
```


変更後、PCを再起動してください。

#### chshが失敗する場合
```
chsh: PAM authentication failed
```
と出て失敗する場合は `/etc/pam.d/chsh` の 
```
auth required pam_shells.so
```
の行を下記のようにコメントアウトするとうまくいく場合があります。
```
# auth required pam_shells.so
```

#### 余談: WSLでシェルを切り替えて、[Hyper](https://hyper.is) で利用する場合
設定ファイル `hyper.js` で `shell` の項目 が `C:\\Windows\\System32\\bash.exe` のままだと bashが起動してしまうので、
`C:\\Windows\\System32\\wsl.exe` にするとログインシェルが起動するようになります。

(`shellArgs` に引数を設定している場合は何も与えず `shellArgs: []` とする必要があると思います)

### zsh-syntax-highlighiting の設定
`.zshrc` の zsh-syntax-highlighiting の項目のコメントを外してください。また、 `source` コマンドが読む先を `zsh-syntax-highlighting` がインストールされたディレクトリ中の `.zsh` ファイルを読むように変更してください。


anyenv のセットアップ
----------------------
anyenv をインストールする前に、下記パッケージをインストールしてください。

| 名称 |  Ubuntu  | macOS/homebrew | 
| --- | -------- | --------------- |
| zlib | zlib1g-dev | ※初期装備 |
| libssl / OpenSSL | libssl-dev | openssl |
| libffi | libffi-dev | libffi |
| libyaml | libyaml-dev | libyaml |
| libreadline | libreadline-dev | readline |
| libsqlite3 | libsqlite3-dev | sqlite |
| libbz2-dev | libbz2-dev | 不要 |

注) 環境によってはGCC, makeがインストールされていないことがあるので各envのセットアップでこけたら入れてください。、

#### （参考までに、ビルドに必要なパッケージ一覧）
- [rbenv, Ruby](https://github.com/rbenv/ruby-build/wiki)
- [pyenv, Python](https://github.com/pyenv/pyenv/wiki/Common-build-problems)

まず、 [riywo/anyenv](https://github.com/riywo/anyenv) を `~/.anyenv`にクローンします。

### anyenv, nodenv, rbenv, pyenv のセットアップ
``` sh
$ git clone https://github.com/riywo/anyenv ~/.anyenv
```

1. `.zshrc` 中の「PATH ZONE」の「anyenv」のコメントアウトと, 「ANYENV ZONE」のコメントアウトを解除します。
2. `$ exec $SHELL -l` します。
3. `anyenv` コマンドが通るか確認します。
4. `rbenv`, `pyenv`, `nodenv` `goenv` は非常によく使うので、セットアップします。4つとも同文なので、`__env`と表記します。
5. `$ anyenv install __env` します。 終わったら各__env実行前に `$ exec $SHELL -l`しておきましょう。
6. `$ __env install --list` で導入できるバージョンの一覧を表示。一番新しいやつを `$__env install (バージョン)`でインストールします。 ※Rubyは時間がかかるので注意!!
7. `$__env global (バージョン)` でグローバルで使用するバージョンをセットします。 `pyenv` は、 バージョンを `python` コマンドで使用するバージョン, `python3` コマンドで使用するバージョン, `python2` コマンドで使用するバージョンの順で空白区切りで与えてください。
8. `$ gem install bundler` にて、指定したrubyのバージョンに対して `bundler` と `neovim` をインストールしてください。
9. 環境変数 `$GOPATH` を設定します。`.zshrc` の `GOPATH` の行をコメントアウト解除してください.
10. `$GOPATH` のディレクトリを作ります. 例では` ~/go` に作ることになっています. 例の通りにするには, `mkdir ~/go` するか 添付の `make-go-dir.sh` を実効してください.

### pyenv-virtualenv のセットアップ
neovim で使うため、pyenv-virtualenv をセットアップします。

``` sh
$ git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv
# 本来はここで `eval $(pyenv virtualenv-init -)` を zshrc に書き込む必要があるが、すでにdotfilesで準備されているので省略
$ pyenv virtualenv (インストールしたpython2のバージョン番号) neovim2
$ pyenv activate neovim2
$ pip2 install neovim

$ pyenv virtualenv (インストールしたpython3のバージョン番号) neovim3
$ pyenv activate neovim3
$ pip install neovim
```

### nodenv のデフォルトインストールのセットアップ
``` sh
$ nodenv default-packages install --all # これまでにインストールされたnodeのバージョンに対して最初からほしいnpmパッケージをインストール
```
を実行してください。

NeoVimのインストール
---------------------------------

### Linux の場合の事前準備
`xsel`, `xselect` をインストールしてください。

### インストール
NeoVim をインストールしてください。

※ Ubuntu (やDebianも?)で `apt install neovim` でインストール neovim は古い (2020-05-01現在) なので、[公式からバイナリを落として](https://github.com/neovim/neovim/releases/tag/stable) `/usr/local/bin` に入れることをおすすめする。

.tar.gz を解凍すると `bin` と `share` が入っているので、下記で突っ込む
``` sh
$ sudo rsync -av bin /usr/local
$ sudo rsync -av share /usr/local
```

### dein.vim のインストール
下記を実行してください

```sh
curl https://raw.githubusercontent.com/Shougo/dein.vim/master/bin/installer.sh > installer.sh
# For example, we just use `~/.cache/dein` as installation directory
sh ./installer.sh ~/.cache/dein
```

### nvim-typescript の動作確認
NeoVim を起動するとプラグインのインストールが開始されます。

次に、拡張子が `.ts` のファイルを開きエラーが出ないことを確認してください。エラーが出る場合は

``` sh
$ npm i -g npm
``` 

した後に、 NeoVim で　`:UpdateRemotePlugins` を実行してください。

Visual Studio Code
---------------------------------
### 通常の場合
- GUI環境であれば、[Visual Studio Code](https://code.visualstudio.com/) をインストールしてください。
  - extension: `Remote - SSH` をインストールしてください
  - extension: `Vim` をインストールしてください

### Windows Subsystem on Linux もしくは Windows から Hyper-V 上の Linux を操作する環境を整備する場合
- ホストマシンとなるWindowsに、[Visual Studio Code](https://code.visualstudio.com/) をインストールしてください。
  - extension: `Remote - SSH` をインストールしてください
  - extension: `Remote - WSL` をインストールしてください
  - extension: `Vim` をインストールしてください
  - Windows から Hyper-V 上の Linux を操作する場合は、SSHができるように設定してください
  - ホストマシンで dotfiles 内の `install-vscode-settings.bat` を実行してください

### その他
- IME切り替えを Alt + \` に割り当てている場合、メニューバーの設定を custom -> native に変更すると改善することがあります

各種設定ファイルの配置・ディレクトリ作成
------------------------------------
anyenv, nodenv, vscode, neovim の設定が完了していることを確認して `bootstrap.sh` を実行してください。

neovim で `:checkhealth` を実行し、ruby, python, node の各providerが正しくセットされていることを確認してください。コピーされる `init.vim` では rbenv, pyenv, nodenvをこの手順書に書いてあるとおりにセットアップされていることを前提に書いてあります。また、rbenv, nodenv はインストールしたバージョンをハードコードしている部分があるので、適宜バージョン番号を書き換えてください。

パッケージ導入その1 (dotfilesが絡みそうなもの)
----------------------------------

下記は Debian/Ubuntu におけるパッケージ名です。
ディストロやOSが違う場合は適当に読み替えてください。

- git
- tmux
- curl

SSH鍵の生成
-------------------

GitHub, 管理している各サーバに公開鍵を登録します。

``` sh
$ ssh-keygen -t ed25519
```

dotfilesのclone
----------------
配置予定のdotfilesをGitHubからcloneし、 `~/dotfiles` に仮置します。

``` sh
$ git clone git@github.com:matsuyuki-a/dotfiles.git ~/dotfiles
```

.gitconfig, .npmrcの配置
----------------

``` sh
$ cp ~/dotfiles/.gitconfig ~
$ cp ~/dotfiles/.npmrc ~
```

名前とメールアドレスを変更する必要がある場合は変更してください。

tmuxの設定
-------------------------
macOS sierra以上の場合、先に
``` sh
$ brew install reattach-to-user-namespace
```
してください。

1. `.tmux.conf` を`~/dotfiles` からホームディレクトリにコピーします。
2. `.tmux.conf` を開き、ステータスラインの色を好みのものにします。macOS sierra以上の場合はreattach〜が書かれている行のコメントを外します。

その他必要なパッケージを導入
-----------------

* 追加予定: CentOS (+EPEL+REMI), OpenSUSE, Arch, Windows (chocolatey)

| 名称 |  Ubuntu  | macOS/homebrew | 
| --- | -------- | --------------- |
| GCC | gcc      | gcc ※ XCodeの「`gcc`」(中身は `clang` ) と区別するためエイリアス設定必要。   |
| GDB | gdb      | gdb ※ XCodeの「`gdb`」(中身は `lldb` )と区別するためエイリアス設定必要。[さらに要署名](http://qiita.com/takahashim/items/204ffa698afe09bd4e28)。|
| Make | make    | ※ XCodeに同梱。 |
| autoconf | autoconf | autoconf |
| automake | automake | automake |
| nkf | nkf | nkf |
| OpenSSH (Client) | openssh-client | ※初期装備 |
| TeX Live | texlive | ※ [MacTeX](http://www.tug.org/mactex/) を導入してください。 |
| sl | sl | sl | 
| tig | tig | tig | 
| exFAT対応 | exfat-fuse exfat-utils | 不要 |
| Firefox | firefox | 公式からダウンロードしてください。 |
| Chrome / Chromium | chromium-browser | 公式からダウンロードしてください。 |
| Flash Player | pepperflashplugin-nonfree を導入後、設定作業。 | 公式からダウンロードしてください。 | 
| Gimp | gimp | `$ brew cask install gimp` |
| Fcitx | fcitx | 不要 |
| Mozc / Google 日本語入力 | mozc-server fcitx-mozc mozc-utils-gui | 公式からダウンロードしてください。 |
| 7zip | p7zip-full | 公式からダウンロードしてください。 |
| Docker | docker.io | 公式からダウンロードしてください。 |
| docker-compose | docker-compose | 公式からダウンロードしてください。 |
| language-pack-ja | language-pack-ja | 不要 |
| yarn | [yarn:リポジトリの追加が必要](https://yarnpkg.com/ja/docs/install#debian-stable) | `$ brew install yarn --ignore-dependencies` |
<!-- (CentOSは, epel-releaseを入れてからdocker-ioをインストール) -->

### pepperflashの設定作業 (Linux上Chromeのみ)
``` sh
$ sudo update-pepperflashplugin-nonfree --install
$ sudo update-pepperflashplugin-nonfree --status # 確認
```
Chrome で chrome://components/ を開いて Adobe Flash Player があることを確認する






OpenJDK のセットアップ
--------------------------
※ `jdk-xx` は必要なバージョンに読み替えてください。

1. `/opt` 下にディレクトリ `java` を作成します。
2. https://jdk.java.net から ほしいバージョンのJDK(`.tar.gz`)をダウンロードします。
3. ダウンロードしたファイルを `tar xvzf` で `/opt/java` 下に解凍します。 （ パスは `/opt/java/jdk-xx` のようになる。)
4. `~/.zshrc` の `JAVA_HOME` の設定行と、 `Oracle JDK` の `PATH` の設定行のコメントアウトを解除します。 `JAVA_HOME` については適宜ディレクトリ名を修正してください。
5. `exec $SHELL -l` してから コマンド `javac`, `java` などが通るか確かめてください。

npm のログイン
------------------
``` sh
$ npm adduser
```
して、npmjs.com の ID, パスワード, メールアドレスでログインしてください。

公式からDLする
---------------
下記は公式サイトからDLして、インストールしてください。
- [Slack](https://slack.com/downloads/)
- [Discord](https://discordapp.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) Community
- [Eclipse](https://www.eclipse.org/downloads/) JavaEE (必要に応じて)

その他のdotfileの調整
-------------------------
各dotfileを環境によって合わせて、ホームディレクトリ下に配置してください。

**要注意!**:

Windows Subsystems for Linux の環境を整備する場合、
Gitの改行コードを必ずCRLFとし、Windowsの方のGitと同じにしてください!!
守らないと大変なことになります!!



プリンタドライバの導入
-------------------
環境に合わせてプリンタのドライバを導入する.

参考: [EPSONのLinuxドライバ検索](http://download.ebz.epson.net/dsc/search/01/search/?LG2=JA&OSC=LX)

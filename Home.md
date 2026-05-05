PC環境構築
============
このWikiでは、下記のような環境の構築を行います。

- macOS
- Ubuntu
- Windows + Ubuntu on Windows Subsystem for Linux (WSL2)

**ここに書かれている内容については、内容の一切を保証しません。**

WSLの場合の下準備
---------------------------------
管理者モードで Powershell を開いて
```ps1
PS> wsl --install
```
を実行してください。実行後、Windowsの再起動が必要です。

以下は古い手順
<details>

### WSL を WSL2 に変換する
```ps1
PS> wsl -l -v
```
でディストリビューションの一覧を表示し、使いたいディストリビューションがもしバージョンが1になっていれば、

```ps1
PS> wsl --set-version (変換したいOS) 2
```

で変換する。

</details>

### Windows の PATH を除外するようにする
1. `/etc/wsl.conf` を開いて（なければ作る）、下記の内容を書いて保存してください

```
[interop]
appendWindowsPath = false 
```

**要注意!**:

ここで、Windows側のパスを除外しないと、Linux側にもWindows側にもGitがインストールされている場合に
改行コードの設定が異なる環境が混在するようになるため、Git使用時に重大な事故に繋がる可能性があります。必ず除外してください。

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

※これをやらないと node が Windows にもインストールされている場合に asdfのnodeとWindowsのnodeが競合してとてもめんどくさいことになる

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

以下 Hyper を使っていた頃の余談（今使ってない）
<details>
#### 余談: WSLでシェルを切り替えて、[Hyper](https://hyper.is) で利用する場合
設定ファイル `hyper.js` で `shell` の項目 が `C:\\Windows\\System32\\bash.exe` のままだと bashが起動してしまうので、
`C:\\Windows\\System32\\wsl.exe` にするとログインシェルが起動するようになります。

(`shellArgs` に引数を設定している場合は何も与えず `shellArgs: []` とする必要があると思います)
</details>



### zsh-syntax-highlighiting の設定
`.zshrc` の zsh-syntax-highlighiting の項目のコメントを外してください。また、 `source` コマンドが読む先を `zsh-syntax-highlighting` がインストールされたディレクトリ中の `.zsh` ファイルを読むように変更してください。


mise のセットアップ
---------------------
念のため https://mise.run の内容を確認してから 

```sh
$ curl https://mise.run | sh
```

を実行します。

`.zshrc` の MISE ZONE の eval～のコメントアウトを解除し、 `exec $SHELL -l` し、 `mise` コマンドが通ることを確認します。

## node, ruby, python, go, java のセットアップ
以下は node の例。他も同様にセットアップする

### インストールできるバージョンの確認

```sh
$ mise ls-remote node
```

- node は LTSの最新
- ruby は最新
- python は3系の最新
- go は最新
  - `GOPATH` は不要になったので特に設定しない
- java は最新 (OpenJDK がインストールされます)
  - `JAVA_HOME` は自動で設定されるので手動では設定しない

のバージョンを控えておく

### インストール
以下はnode 24.15.0 の例。言語とバージョンは適当に書き換える。バージョンは先程控えたもの。

```sh
$ mise install node@24.15.0
$ mise use -g node@24.15.0
```


asdf のセットアップ
----------------------
asdf をインストールする前に、下記 Wiki を参考にパッケージをインストールしてください。
- https://github.com/rbenv/ruby-build/wiki#suggested-build-environment
- https://github.com/pyenv/pyenv/wiki

注) 環境によってはGCC, makeがインストールされていないことがあるので各envのセットアップでこけたら入れてください。


#### （参考までに、ビルドに必要なパッケージ一覧）
- [Ruby](https://github.com/rbenv/ruby-build/wiki)
- [Python](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)

### asdf のインストール
※ このページでは Homwbrew を使わないやり方で記述しています。

https://asdf-vm.com/guide/getting-started.html

バージョンは適宜最新に読み替えてください
```sh
$ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.13.1
```

.zshrc の　`. "$HOME/.asdf/asdf.sh"` のコメントアウトを解除します。


### nodejs, ruby, python, golang 各プラグインのインストールと設定
`___` の部分は各プラグイン(nodejs, ruby, python, golang) に読み替えてください

1. `asdf plugin add ____`
2. `asdf install ____ latest`
3. `asdf global ____ latest`
4. `exec $SHELL -l`

#### 最新版以外をインストールしたいとき

1. `asdf list all ____` でバージョン一覧を表示
2. `asdf install ____ 【バージョン名】`
3. `asdf global ____ 【バージョン名】`
4. `exec $SHELL -l`

#### Python2 と Python3 を共存させたいとき

Python2 はサポートが終了しているため、基本的には設定不要と思われますが、どうしてもという場合は以下に従って設定してください。

https://github.com/asdf-community/asdf-python#using-multiple-versions-of-python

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
anyenv, nodenv, vscode, の設定が完了していることを確認して `bootstrap.sh` を実行してください。


パッケージ導入その1 (dotfilesが絡みそうなもの)
----------------------------------

下記は Debian/Ubuntu におけるパッケージ名です。
ディストロやOSが違う場合は適当に読み替えてください。

- git
- tmux
- tmuxinator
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

Ubuntu 日本語関連パッケージの導入
-----------------
Ubuntu の場合、下記手順で `ubuntu-default-ja` パッケージを導入してください。（[Ubuntu 日本語 Remix 休止](https://www.ubuntulinux.jp/News/ubuntu2404-ja-remix)に伴う対応です）

```sh
$ sudo wget https://www.ubuntulinux.jp/sources.list.d/noble.sources -O /etc/apt/sources.list.d/ubuntu-ja.sources
$ sudo apt -U upgrade
$ sudo apt install ubuntu-defaults-ja
```

その他必要なパッケージを導入
-----------------

* 追加予定: CentOS (+EPEL+REMI), OpenSUSE, Arch, Windows (chocolatey)

| 名称 |  Ubuntu  | macOS/homebrew | 
| --- | -------- | --------------- | 
| GCC | gcc      | 【XCode の clang で事足りる場合はスキップ可】gcc ※ XCodeの「`gcc`」(中身は `clang` ) と区別するためエイリアス設定必要。   |
| GDB | gdb      | 【XCode の lldb で事足りる場合はスキップ可】gdb ※ XCodeの「`gdb`」(中身は `lldb` )と区別するためエイリアス設定必要。[さらに要署名](http://qiita.com/takahashim/items/204ffa698afe09bd4e28)。|
| Make | make    | ※ XCodeに同梱。 |
| autoconf | autoconf | autoconf |
| automake | automake | automake |
| nkf | nkf | nkf |
| OpenSSH (Client) | openssh-client | ※初期装備 |
| TeX Live | texlive | ※ [MacTeX](http://www.tug.org/mactex/) を導入してください。 |
| tig | tig | tig | 
| Firefox | firefox | 公式からダウンロードしてください。 |
| Chrome / Chromium | chromium-browser | 公式からダウンロードしてください。 |
| Gimp | gimp | `$ brew install --cask gimp` |
| Fcitx | fcitx | 不要 |
| Mozc / Google 日本語入力 | mozc-server fcitx-mozc mozc-utils-gui | 公式からダウンロードしてください。 |
| 7zip | p7zip-full | 公式からダウンロードしてください。 |
| Docker | docker.io | 公式からダウンロードしてください。 |
| docker-compose | docker-compose | 公式からダウンロードしてください。 |
| language-pack-ja | language-pack-ja | 不要 |
| yarn | [yarn:リポジトリの追加が必要](https://yarnpkg.com/ja/docs/install#debian-stable) | `$ brew install yarn --ignore-dependencies` |
<!-- (CentOSは, epel-releaseを入れてからdocker-ioをインストール) -->

※ golang 版 docker compose 登場に伴い、 (python版の) docker-compose を個別に入れる必要はなくなりました。
golang 版で不具合が出る場合は  `docker-compose` を個別にインストールしてください。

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
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) Community (ライセンスがある場合はUltimate)
- [Eclipse](https://www.eclipse.org/downloads/) JavaEE (必要に応じて)

その他のdotfileの調整
-------------------------
各dotfileを環境によって合わせて、ホームディレクトリ下に配置してください。




プリンタドライバの導入
-------------------
環境に合わせてプリンタのドライバを導入する.

参考: [EPSONのLinuxドライバ検索](http://download.ebz.epson.net/dsc/search/01/search/?LG2=JA&OSC=LX)

Crostini環境でIME入力できるようにする
--------------------
ChromeOS 内の Linux (Crostini) 環境でIMEのセットアップをするのに以下の手続きが必要。
※ Experimental なので注意

https://qiita.com/Daru-IBN5100/items/a32cb35238bd968d2a4b
 

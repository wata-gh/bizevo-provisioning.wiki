## setup

環境構築用のプロジェクトをクローンします。

```
git clone https://github.com/wata-gh/bizevo-provisioning.git
```

### vagrant
vagrant が入っていない場合はインストールします。

[vagrant official site](https://www.vagrantup.com/)

#### Mac
```bash
for Mac
# Homebrew caskでインストール
# Homebrewがない場合Homebrewのインストール
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
# caskもない場合caskのインストール
brew install caskroom/cask/brew-cask

# インストール
brew cask install vagrant
```

#### Windows
```bash
for Window
# chocolateyがない場合
# 管理者権限のコマンドプロンプトを立ち上げて
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin

# インストール
choco install vagrant
```

### VirtualBox

VirtualBox が入ってない場合はインストールします。

[virtualBox offcial site](https://www.virtualbox.org/)

#### Mac
```bash
for Mac
brew cask install virtualbox
```

#### Windows
```bash
for Window
choco install virtualbox
```

### vagrant-berkshelfとberkshelf をインストールします。

```
vagrant plugin install vagrant-berkshelf
gem install berkshelf
```

### vagrant起動

vagrant を立ち上げます

```
vagrant up
```

boxの関係上一回エラーが出ます。  
エラーがでなければ下のsshの設定に進んでください。

```
Vagrant::Errors::LinuxMountFailed: Failed to mount folders in Linux guest. This is usually because
the "vboxsf" file system is not available. Please verify that
the guest additions are properly installed in the guest and
can work properly. The command attempted was:

mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant

The error output from the last command was:

/sbin/mount.vboxsf: mounting failed with the error: No such device
```

boxを作り直す必要があります。

```
# vmにssh接続
vagrant ssh
# box作り直し
[vagrant@localhost ~]$ sudo /etc/init.d/vboxadd setup
# vmから抜ける
exit
```

vagrant を再起動します。

```
vagrant halt
vagrant up
```

エラーがでなければOK!

ssh の設定をします。

```
vagrant ssh-config --host bizevo >> ~/.ssh/config
```

これで ssh bizevo で入れるよになりました。

```
ssh bizevo
```

いったん抜けて chef をインストールします。

```
gem install chef
gem install knife-solo
```

chef等必要な物を vm へ準備して構成管理を実行。

```bash
knife solo prepare bizevo
knife solo cook bizevo
```

sshエラーが出たら以下で試してください。

パスワードを聞かれるので、「vagrant」と入力。
```
knife solo prepare vagrant@bizevo
```

実際の構成管理実行。

```
knife solo cook vagrant@bizevo
```

```
Chef Client finished, 41/56 resources updated in 837.607719884 seconds
```
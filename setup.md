## setup

環境構築用のプロジェクトをクローンします。

```
git clone https://github.com/wata-gh/bizevo-provisioning.git
```

vagrant が入っていない場合はインストールします。

[vagrant official site](https://www.vagrantup.com/)

virtualBox が入ってない場合はインストールします。

[virtualBox offcial site](https://www.virtualbox.org/)

vagrant-berkshelf vagrant-omnibus をインストールします。

```
vagrant plugin install vagrant-berkshelf
vagrant plugin install vagrant-omnibus
```

```
gem i berkshelf
```

boxファイルの準備をします。

```
vagrant box add centos7 https://f0fff3908f081cb6461b407be80daf97f07ac418.googledrive.com/host/...
```

vagrant を立ち上げます

```
vagrant up
```


怒られました。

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

起動はしているようなので、sshします

```
vagrant ssh
```

これでなおるらしい。

```
sudo /etc/init.d/vboxadd setup
```

vagrant を再起動します。

```
exit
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

よくわからないけど　berks します。

```
berks install
```

レシピを vm 側へ

パスワードを聞かれるので、「vagrant」と入力。
```
knife solo prepare vagrant@bizevo
```

```
knife solo cook vagrant@bizevo
```

```
Chef Client finished, 41/56 resources updated in 837.607719884 seconds
```
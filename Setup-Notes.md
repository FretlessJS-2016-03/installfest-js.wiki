[MEAN stack development with Vagrant](http://thejackalofjavascript.com/vagrant-mean-box/)
[Vagrant on Ubuntu](https://www.howtoforge.com/tutorial/ubuntu-vagrant-install-and-getting-started/)

```shell
$ vagrant init ubuntu/precise64
```

On Guest:
```shell
% do-release-update
```

Wait for reboot.

```shell
$ vagrant provision
$ vagrant up
```


On your _host_ OS:
```shell
$ vagrant plugin install vagrant-vbguest
$ vagrant halt
$ vagrant provision
$ vagrant ssh
```

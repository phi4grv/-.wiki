# Set Up Ubuntu

## KVM
```
auto br0
iface br0 inet dhcp
        bridge_ports eth0
        bridge_stp off
        bridge_fd 0
        bridge_maxwait 0
```
```
> sudo -i
> apt install qemu-kvm libvirt-bin virtinst bridge-utils cpu-checker
> sudo adduser `id -un` libvirtd

> apt install libosinfo-bin libguestfs-tools virt-top

> virt-install \
--name ubuntu1604 \
--ram 4096 \
--disk path=$HOME/vms/ubuntu1604.qcow2,size=20 \
--vcpus 2 \
--os-type linux \
--os-variant ubuntu16.04 \
--network bridge=br0 \
--graphics none \
--console pty,target_type=serial \
--location 'http://archive.ubuntu.com/ubuntu/dists/xenial/main/installer-amd64/' \
--extra-args 'console=tty0 console=ttyS0,115200n8 serial'

# after installation, back to KVM host and shutdown the guest like follows
> virsh shutdown ubuntu1604 

# mount guest's disk and enable a service like follows
> guestmount -d ubuntu1604 -i /mnt 
> ln -s /mnt/lib/systemd/system/getty@.service /mnt/etc/systemd/system/getty.target.wants/getty@ttyS0.service 
> umount /mnt

# start guest again, if it's possible to connect to the guest's console, it's OK all
> virsh start ubuntu1604 --console
```

## Shell
* Homeshick
```
git clone git://github.com/andsens/homeshick.git $HOME/.homesick/repos/homeshick
printf '\nsource "$HOME/.homesick/repos/homeshick/homeshick.sh"' >> $HOME/.bashrc
```

```
homeshick clone git@bitbucket.org:phi4grv/dotfiles.git
sudo apt install tmux silversearcher-ag

git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

* Zsh
```
sudo apt-get install zsh sqlite3
homeshick clone git@bitbucket.org:phi4grv/zgen.git
zsh
~/.zgen/local/fzf/init-marks.sh
chsh -s $(which zsh)
```
* Vim
```
sudo apt install vim-nox
homeshick clone git@bitbucket.org:phi4grv/nvim.git
ln -s ~/.config/nvim ~/.vim
ln -s .config/nvim/init.vim .vimrc
```

## Developement
```
sudo apt install build-essential
sudo apt install default-jdk
```
* Ctags
```
sudo apt install autoconf pkg-config
git clone https://github.com/universal-ctags/ctags.git
cd ctags
./autogen.sh 
./configure
make
sudo make install
```

## Docker
```
 sudo apt install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt update
sudo apt install docker-ce
```

## Tip
```
It is almost always possible to setup a reverse ssh connection using SSH port forwarding. Just add RemoteForward 127.0.0.1:2222 127.0.0.1:22 to the servers entry in your local .ssh/config, and then execute ssh -p 2222 127.0.0.1 on the remote machine, which will then redirect the 
```
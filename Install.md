An install guide for nixos users

1. get nixos unstable
```shell
wget -O nixos.iso https://channels.nixos.org/nixos-unstable/latest-nixos-minimal-x86_64-linux.iso
```

2. write it to a usb drive and boot into the installer

3. do your partitions

4. install the dotfiles
```shell
nix-shell -p git nixFlakes
git clone https://github.com/nuxshed/dotfiles
cd dotfiles

# create a new host
# don't forget to set the hostname
mkdir hosts/<host>
nixos-generate-config --root /mnt --dir /root/dotfiles/hosts/<host>
rm -f hosts/<host>/configuration.nix
cp hosts/earth/default.nix hosts/<host>/default.nix

# make any changes you need to do
vim hosts/$HOST/default.nix

# install
nixos-install --root /mnt --impure --flake .#
```
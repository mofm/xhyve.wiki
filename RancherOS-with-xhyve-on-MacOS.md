1. Download latest vmlinuz on Rancheros GitHub from [here](https://releases.rancher.com/os/latest/initrd)

2. Download latest initrd on Rancheros Github from [here](https://releases.rancher.com/os/latest/vmlinuz)

3. Download rancheros.iso from [here](https://releases.rancher.com/os/latest/rancheros.iso)

4. Create disk image for install to disk:

 `$ mkfile 5g rancheros.img`

5. run rancheros_install.sh script and boot rancheros:

 `$ ./rancheros_install.sh`

6. login with user rancher

7. create cloud-config.yml file and add ssh your public key:

 `$ vi cloud-config.yml`

    `#cloud-config`

    `ssh_authorized_keys:`

    `  - ssh-rsa AAA...`

8. start rancheros installing:

    `$ sudo ros install -c cloud-config.yml -d /dev/vda`

9. copy installed vmlinuz and initrd to host directory:

 `$ mount /dev/vda1 /mnt/`

 `$ scp vmlinuz-v0.7.1-rancheros $USER@192.168.64.1:/Users/$USER/$WORKING_DIRECTORY`

 `$ scp initrd-v0.7.1-rancheros $USER@192.168.64.1:/Users/$USER/$WORKING_DIRECTORY`

and finally

10. boot rancheros from disk

 `$ ./rancheros_boot.sh`
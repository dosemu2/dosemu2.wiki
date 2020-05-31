## Ubuntu and other debian-based distros:

https://code.launchpad.net/~dosemu2/+archive/ubuntu/ppa

You will need to install all three packages: `comcom32`, `fdpp`, and `dosemu2`

It will be easier to follow this procedure:

`sudo add-apt-repository ppa:dosemu2/ppa`  
`sudo apt update`  
`sudo apt install dosemu2`  
`sudo apt install qemu-kvm`  
```sudo adduser `id -un` kvm```  

## Fedora 31:

https://copr.fedorainfracloud.org/coprs/stsp/dosemu2/


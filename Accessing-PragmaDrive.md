# Installation  
As a first step install IPoP GVPN on your system.  
[GVPN setup](https://github.com/pragmagrid/ipop/wiki/GroupVPN--installation)     
The NFS server can be accessed on IPoP IP- 10.254.0.1
  
## Set up NFS (Ubuntu Linux).
  
Install NFS client.  
  
```bash
sudo apt-get install portmap nfs-common
```    
Create a directory to be used as mount-point for NFS.  
```bash
mkdir pragmadrive
```  
Mount NFS share drive.
```bash
sudo mount 10.254.0.1:/home/ipop-user/PragmaDrive pragmadrive/
```  
Test if you can access the contents on the remote drive.  
```bash
cat pragmadrive/welcome.txt 
Welcome to PragmaDrive!!!
```  
If you see the contents of remote file "welcome.txt" you are good to go.    

References:  
[NFS tutorial for Ubuntu](http://www.ubuntugeek.com/how-to-configure-nfs-server-and-client-configuration-on-ubuntu-14-04.html)  

[Ubuntu- NFS Docs-Official](https://help.ubuntu.com/community/SettingUpNFSHowTo#NFS_Client)


#Getting Started  

## Install IPOP  
As a first step install IPoP GVPN on your system.  
[GVPN setup](https://github.com/pragmagrid/ipop/wiki/GroupVPN--installation)     

  
## Set up NFS (Ubuntu Linux).
  
**1.**  Install NFS client.  
  
```bash
    sudo apt-get install portmap nfs-common
```    
**2.** Create a directory to be used as mount-point for NFS.  
```bash
    mkdir pragmadrive
```  
**3.** Mount NFS share drive.
```bash
    sudo mount 10.254.0.1:/home/ipop-user/PragmaDrive pragmadrive/
```   
Where 10.254.0.1 is IPOP address of the NFS server and '/home/ipop-user/PragmaDrive' is the path of the NFS share on the server.  

**4.** Test if you can access the contents on the remote drive.  
```bash
    cat pragmadrive/welcome.txt 
    Welcome to PragmaDrive!!!
```  
If you see the contents of remote file "welcome.txt" you are good to go.    

References:  
[NFS tutorial for Ubuntu](http://www.ubuntugeek.com/how-to-configure-nfs-server-and-client-configuration-on-ubuntu-14-04.html)  

[Ubuntu- NFS Docs-Official](https://help.ubuntu.com/community/SettingUpNFSHowTo#NFS_Client)  
  
[NFS with IPv6](https://ekuric.wordpress.com/2012/12/29/export-nfs4-share-and-mount-it-using-ipv6-address/)


Welcome to the -Record-thoughts-and-experiences wiki!

/mnt/hgfs/下不显示共享文件夹的处理办法
使用命令： sudo mount -t fuse.vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
如果每次重启之后想让系统自动挂载 #vi /etc/fstab: 在最后添加一行： .host:/ /mnt/hgfs fuse.vmhgfs-fuse allow_other 0 0
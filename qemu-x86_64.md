rock 4c plusのqemuは無いので  
x86_64でlinuxを動かしてアプリケーションレイヤの確認を行う。

```
git clone git@github.com:buildroot/buildroot.git original
cd original
make qemu_x86_64_defconfig
make
```

以下でcui環境は立ち上がる
```
qemu-system-x86_64 \
    -M pc \
    -kernel ./output/images/bzImage \
    -drive file=./output/images/rootfs.ext2,if=virtio,format=raw \
    -append "root=/dev/vda console=ttyS0" \
    -net user,hostfwd=tcp:127.0.0.1:3333-:22 \
    -net nic,model=virtio \
    -nographic
```

rock 4c plusのqemuは無いので  
x86_64でlinuxを動かしてアプリケーションレイヤの確認を行う。

```
git clone git@github.com:buildroot/buildroot.git original
cd original
make qemu_x86_64_defconfig
make
```

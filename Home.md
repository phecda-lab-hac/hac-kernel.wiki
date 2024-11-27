This is an example of running on a single machine, but of course you can run it on two machines that are actually connected to a CXL memory pool.
Create a QCOW2 disk file, install the image, and use it as the host computer. During the installation process, uncheck the box for LVM.

```bash
qemu-img create -f qcow2 hac_host.qcow2 100G
qemu-system-x86_64 -enable-kvm -cpu host -m 4G -smp 2 -hda hac_host.qcow2 -boot d -cdrom ubuntu-22.04.4-live-server-amd64.iso
```
After installation, run the host with the following command.

```bash
qemu-system-x86_64 -machine pc,nvdimm=on -enable-kvm -cpu host -m 8G,slots=4,maxmem=16G -smp 4 -drive if=virtio,file=./hac_host.qcow2 -net nic -net user,hostfwd=tcp::3871-:22 -object memory-backend-ram,id=mem1,share=on,size=3G,prealloc=on -device nvdimm,memdev=mem1,id=nvdimm1
```

Add a line `PermitRootLogin yes` to`/etc/ssh/sshd_config`.

`ssh -p3871 root@127.0.0.1` Enter the HAC host, download the code, and compile the hac-kernel and hac-qemu:

```bash
mkdir /root/hac && cd hac
git clone git@github.com:phecda-lab-hac/hac-kernel.git
git clone git@github.com:phecda-lab-hac/hac-qemu.git
wget "http://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img"

apt update && apt-get install build-essential ninja-build zlib1g-dev libglib2.0-dev libpixman-1-dev
cd /root/hac/hac-qemu
./configure --target-list=x86_64-softmmu --enable-kvm --disable-docs --disable-werror
make -j3
```

```bash
cd /root/hac/hac-kernel
apt install -y build-essential flex bison libssl-dev libelf-dev libncurses-dev ndctl
make menuconfig
```
check `Virtualization --> KVM distributed software memory support` (make sure `CONFIG_KVM_DSM` is enabled)
```bash
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
make -j5
make modules_install
make install
```

Reboot to use the new kernel.

In the host, create a dax device.

```bash
ndctl create-namespace -f -e namespace0.0 -m devdax
```

Run the aggregated vm.

```bash
# node 1:
/root/hac/hac-qemu/x86_64-softmmu/qemu-system-x86_64 \
-M memory-backend=m0,kernel-irqchip=off \
-drive file=/root/hac/cirros-0.6.2-x86_64-disk.img,if=ide \
-object memory-backend-file,id=m0,mem-path=/dev/dax0.0,size=1G,share=on,prealloc=on,align=2M \
-smp 2 \
-mem-prealloc \
-m 1G \
-nographic \
-enable-kvm \
-local-cpu "1,start=0,iplist=127.0.0.1 127.0.0.1"

# node 2:

/root/hac/hac-qemu/x86_64-softmmu/qemu-system-x86_64 \
-M memory-backend=m0,kernel-irqchip=off \
-object memory-backend-file,id=m0,mem-path=/dev/dax0.0,size=1G,share=on,prealloc=on,align=2M \
-smp 2 \
-mem-prealloc \
-m 1G \
-nographic \
-enable-kvm \
-local-cpu "1,start=1,iplist=127.0.0.1 127.0.0.1"
```

To use GiantVM's DSM implementation: enable `DSM_TRANSFER_PAGE` and `DSM_WRITE_GUEST_PAGE` and disable `FLUSH_GFN_METHOD_3` in the hac-kernel code.

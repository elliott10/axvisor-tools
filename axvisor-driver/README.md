# AxVisor IVC publish and subscribe between Linux and Arceos

* Compile
```bash
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 KDIR=~/hypervisor/linux-5.10.264
```

* copy to guest
```bash
scp -P 5555 axvisor.ko root@localhost
```

* Test
```bash
scp -P 5555 -r ../ivc_demos root@localhost:
ssh -p 5555 root@localhost

# in guest
insmod axvisor.ko
cd ~/ivc_demos
gcc axivc_subscribe.c -o axivc_subscribe
gcc axivc_publish.c -o axivc_publish

# Message Receiver
./axivc_subscribe <VmId> <Key>

# Message Sender
./axivc_publish

```

* Demo on Linux and ArceOS (with os image: ivc_tester_aarch64-qemu-virt.bin)

```
root@kernel:~/ivc_demos# ls
axivc_publish  axivc_subscribe  axvisor.ko

root@kernel:~/ivc_demos# ./axivc_subscribe 2 0xdeadbeef
Read from device: Hello from IVC Tester! Time: 696.637141936s
Read from device: Hello from IVC Tester! Time: 696.637141936s
Read from device: Hello from IVC Tester! Time: 704.638212368s

root@kernel-6:~/tmp/old10# ./axivc_publish
Read from device: Hello from axvisor_ivc_publisher_vdev!
Enter the content to write to the device: hello
Wrote 28 bytes to device

root@kernel:~/ivc_demos# ./axivc_subscribe 1 0xdeadbeef
...
```

How to build

reference: https://github.com/Rust-for-Linux/linux/blob/rust/Documentation/rust/quick-start.rst

# Creating a VM

I've just installed ARM64 debian with Qemu on my macbook.
* http://phwl.org/2022/qemu-aarch64-debian/

That document does not use the HW accellator.
So I used below commands.

```
user@giomac debian % cat install.sh
#!/bin/bash
qemu-system-aarch64 \
    -accel hvf \
    -M virt,highmem=on \
    -cpu host \
    -smp 4 \
    -m 4096 \
    -net nic -net user \
    -kernel ./linux -initrd ./initrd.gz -append "console=ttyAMA0" \
    -hda ./disk.qcow2 \
    -drive file=./debian-11.5.0-arm64-netinst.iso,id=cdrom,if=none,media=cdrom \
    -device virtio-scsi-device -device scsi-cd,drive=cdrom -nographic
user@giomac debian % cat boot.sh
#!/bin/bash
qemu-system-aarch64 \
    -accel hvf \
    -M virt,highmem=on \
    -cpu host \
    -smp 4 \
    -m 4096 \
    -net nic -net user,hostfwd=tcp::2222-:22 \
    -kernel ./vmlinuz-5.10.0-18-arm64 -initrd ./initrd.img-5.10.0-18-arm64 \
    -append "root=/dev/vda2 console=ttyAMA0" \
    -drive if=virtio,file=./disk.qcow2,format=qcow2,id=hd \
    -device intel-hda -device hda-duplex -nographic
```

# First try

Of course I already installed rustup: https://rustup.rs/
So I downloaded the source code of rust-for-linux and checked if build tools are ready as the document shows.

```
gurugio@debian:~/linux$ git remote -v
origin	https://github.com/Rust-for-Linux/linux.git (fetch)
origin	https://github.com/Rust-for-Linux/linux.git (push)

gurugio@debian:~/linux$ make LLVM=1 rustavailable
***
*** Rust bindings generator 'bindgen' could not be found.
***
make: *** [Makefile:1812: rustavailable] Error 1
```

Fortunately the document(https://github.com/Rust-for-Linux/linux/blob/rust/Documentation/rust/quick-start.rst) explains what to do:
* https://github.com/Rust-for-Linux/linux/blob/rust/Documentation/rust/quick-start.rst#bindgen

And also I installed other tools according to the quick-start document: rustc, libclang, rustfmt and etc.
*Even if you already installed rustc, you HAVE TO override the rustc with the version inside of the source tree.*
At the moment it requries rucst 1.62.0.

# Building kernel

*WARN!: The config file for ARM64 enables CONFIG_MODVERSIONS. That disables CONFIG_RUST accordingly. Disable CONFIG_MODVERSIONS and then you can see the selection menu for CONFIG_RUST.*

1. enable CONFIG_RUST in "General setup"
2. enable Kernel hacking -> Rust hacking -> all
3. enable Kernel hacking -> Sample kernel code -> Rust samples -> all

Now let's start the kernel building.
* LLVM=1: use llvm toolchain
* j8: use 8 cores for faster build
```
make LLVM=1 -j8
```

## install clang, llvm, lld and etc.
```
sudo apt install clang llvm lld
```

You would get a build error "linker 'ld.lld' not found" if you don't install llvm and lld.

If you got an error "openssl/opensslv.h file not found", then install "libssl-dev" package.
You might got some more errors "SOMETHING not found".
IF so, just google that error message and find which package you should install.
Most of the errors are not related to RUST.
Kernel building has many dependencies.

## more errors

Solving "No rule to make target 'debian/canonical-certs.pem', needed by 'certs/x509_certificate_list'." error
```
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --disable SYSTEM_TRUSTED_KEYS
```

# Install new kernel


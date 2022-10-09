
# How to setup VisualStudio Code

Download install VisualStudio Code from the homepage

Click "File" -> "Open Folder" and open the Linux directory

Install rust-analyzer to use "go to definition"
- see https://github.com/Rust-for-Linux/linux/blob/rust/Documentation/rust/quick-start.rst#rust-analyzer
- install an extension "rust-analyzer"
  * There is "Rust" extension but it does not support "go to definition".
- do `make rust-analyzer` in the kernel source directory to create `rust-project.json`
- `go to definition` works for core macros and functions
  * For example, click `File` with right mouse button and select "go to definition".
  * VSCode opens rust/kernel/file.rs and shows `pub struct File` structure.
- install an extension "Emacs Friendly Keymap"

Build and load rust modules
- edit source and open the terminal (short-key is Ctrl+`)
- When you change it, you can build only rust samples: `make M=samples/rust/ LLVM=1`
- load kernel module: `sudo insmod samples/rust/rust_minimal.ko`
- check kernel log: `dmesg` or `tail /var/log/kern.log`

# Setup Qemu and busybox

You built the kernel code and got vmlinux.

Now build an initramfs with Busybox: https://github.com/gurugio/book_linuxkernel_blockdrv/blob/master/environment.md

Here is a script to run a VM with Qemu, Busybox and your kernel.
* -kernel: vmlinux file in your kernel directory
* -initrd: initramfs image built with Busybox
* -virtfs: The vm and host machine can share a directory. You can edit and build your module, then you can test it in the VM.
  * You MUST enable 9P module of the kernel.
    * https://github.com/cirosantilli/linux-kernel-module-cheat/tree/82fab09e1ec0e9b1931eba81f2974b8c8c7b41b9#9p
    * https://superuser.com/questions/628169/how-to-share-a-directory-with-the-host-without-networking-in-qemu
* the last line is for printing the log on your terminal
```
gurugio@gioh-laptop:~/study/rust-brd$ cat boot.sh 
qemu-system-x86_64 -smp 4 -kernel linux/vmlinux \
-initrd ./initramfs/initramfs.cpio.gz \
-virtfs local,path=./linux/samples/rust,mount_tag=host0,security_model=mapped,id=host0  \
-nographic -append "console=ttyS0 rdinit=/init" -enable-kvm
```

Run the boot.sh and you should see the terminal of the VM.
That VM is only for loading your module.
So you don't need to any graphic interface.


# How to setup VisualStudio Code

Download install VisualStudio Code from the homepage

Run VSCode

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
- build only rust samples: `make M=samples/rust/ LLVM=1`
- load kernel module: `sudo insmod samples/rust/rust_minimal.ko`
- check kernel log: `dmesg` or `tail /var/log/kern.log`

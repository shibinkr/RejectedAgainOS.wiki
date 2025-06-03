Welcome to the RejectedAgainOS wiki!

RejectedAgainOS is Rust based OS... exciting project! 

Chapter 1:
* Boots on a computer (or emulator like QEMU)
* Prints Hello World on screen
* Uses no standard library
* Is built from scratch using only Rust

Step 1: Setup Tools
`rustup default nightly`
`rustup component add rust-src llvm-tools-preview`
`cargo install bootimage`
`sudo apt install qemu-system-x86`

Step 2: Create Project
`cargo init --bin RejectedAgainOS`
`mkdir .cargo`

Step 3: File Structure
Create the following files and folders:
`RejectedAgainOS/`
`├── .cargo/`
`│   └── config.toml`
`├── src/`
`│   └── main.rs`
`├── x86_64-rust_os.json`
`└── Cargo.toml`

Step 4: Configure Cargo
`.cargo/config.toml`
This tells Cargo to build for our custom target(x86_64) and use bootimage to run it.

Step 5: Cargo.toml
Configure your package and bootimage.

Step 6: Write the Kernel
* Defines a _start() function that acts as the OS entry point
* Writes "Hello" to the VGA text buffer
* Loops forever to prevent crashing

Step 7: Build and Run
`cargo bootimage`
`target/x86_64-rust_os/debug/bootimage-rust_os.bin`
`qemu-system-x86_64 -drive format=raw,file=target/x86_64-rust_os/debug/bootimage-rust_os.bin`



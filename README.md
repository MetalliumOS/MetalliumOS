# MetalliumOS

[MetalliumOS](https://github.com/MetalliumOS) in one clone: a capability microkernel for AArch64 written in Rust, with its drivers, storage, networking and sessions in user space, plus the desktop and the login screen. This repository only pins the pieces together; each lives in its own repository.

    git clone --recursive https://github.com/MetalliumOS/MetalliumOS
    cd MetalliumOS
    make run

You need `qemu-system-aarch64`, a Rust toolchain (nightly, with the `aarch64-unknown-none-softfloat` target) and `aarch64-linux-gnu-objcopy`. More in [DEVELOPMENT.md](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md) in Metallium-kernel.

| Folder | What it is |
|---|---|
| [Metallium-kernel](https://github.com/MetalliumOS/Metallium-kernel) | The kernel, system programs, storage, program manager, tools |
| [Metallium-networking](https://github.com/MetalliumOS/Metallium-networking) | IP stack, network service, virtio-net driver, HTTP, TLS, Wi-Fi (802.11/WPA2) |
| [Metallium-entropy](https://github.com/MetalliumOS/Metallium-entropy) | The virtio-rng driver |
| [Metallium-graphics](https://github.com/MetalliumOS/Metallium-graphics) | Drawing: command lists, the software renderer, surfaces, glass, Adreno command streams |
| [Metallium-window-service](https://github.com/MetalliumOS/Metallium-window-service) | The desktop: window protocol, compositor, client library and UI toolkit, the start screen, the apps, and the lock screen (the login screen) |

Two more pieces are not pinned here. [Metallium-camera](https://github.com/MetalliumOS/Metallium-camera), the camera stack, is fetched by Cargo when the desktop is built. [Metallium-std](https://github.com/MetalliumOS/Metallium-std), Rust's standard library, is only needed for apps written against it.

The board ports are not included, because the QEMU build does not need them and they are GPL-2.0-only: [MetalliumOS-rock3c](https://github.com/MetalliumOS/MetalliumOS-rock3c) (Radxa ROCK 3C, parked for now) and [Metallium-fajita](https://github.com/MetalliumOS/Metallium-fajita) (OnePlus 6T).

`make update` moves every folder to the newest commit of its repository; commit the result to move the pins.

## Licence

Apache-2.0 OR MIT, at your option (see the licence files in each repository).

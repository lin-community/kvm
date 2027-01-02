# kvm

English | [简体中文](README.zh-CN.md)

Linux `/dev/kvm` ioctl hypervisor backend implementing the frozen `vmm.backend.HypervisorBackend` DIP contract via `dynload >=0.1.7` runtime syscall bridging (`open`/`close`/`ioctl`/`mmap`/`munmap`). Requires Lin `>=0.22.0`.

## Features

- **Strict DIP Implementation**: `KvmBackend` directly implements `vmm.backend.HypervisorBackend` (`vmm = "^0.3.0"`) so `vmm.machine.MicroVm` runs seamlessly on Linux KVM.
- **Exact Linux Kernel UAPI Constants & Layouts**:
  - System/VM/vCPU ioctls: `KVM_GET_API_VERSION (0xAE00)`, `KVM_CREATE_VM (0xAE01)`, `KVM_GET_VCPU_MMAP_SIZE (0xAE04)`, `KVM_SET_USER_MEMORY_REGION (0x4020AE46)`, `KVM_CREATE_VCPU (0xAE41)`, `KVM_CREATE_IRQCHIP (0xAE60)`, `KVM_IRQ_LINE (0x4008AE61)`, `KVM_RUN (0xAE80)`, `KVM_GET_REGS (0x8090AE81)`, `KVM_SET_REGS (0x4090AE82)`, `KVM_GET_ONE_REG (0x4010AEAB)`, `KVM_SET_ONE_REG (0x4010AEAC)`.
  - Exact `@ReprC` binary structs (`KvmUserspaceMemoryRegion` 32 B, `KvmIrqLevel` 8 B, `KvmRegsX86` 144 B, `KvmOneReg` 16 B) always passed by pointer across FFI, plus exact `kvm_run` shared-page byte offsets for `KVM_EXIT_MMIO`, `KVM_EXIT_IO`, `KVM_EXIT_HLT`, `KVM_EXIT_SHUTDOWN`, `KVM_EXIT_IRQ_WINDOW_OPEN`, and `KVM_EXIT_INTR`.
- **Portable Dynamic Bridge (`dynload >=0.1.7`)**: Resolves `open`/`close`/`ioctl`/`mmap`/`munmap` from `libc` (or a configurable mock `.dylib`/`.so` via `KvmBackend.NewWithLibraryPath` / `LIN_KVM_LIB`), returning graceful unsupported errors (`IsUnsupportedError(err) == true`) on non-Linux hosts or when `/dev/kvm` is unavailable.
  > **Linux zero-libc caveat**: On Linux, `ioctl` is currently resolved at runtime via `dynload` (`libc.so.6`/musl) because Lin's zero-libc Linux runtime (`native_linux_sys.lin`) does not yet export `ioctl`. Normal Linux hosts work as expected; pure `FROM scratch` zero-libc containers require an upstream zero-libc `ioctl` export.
- **Real `clang` Mock-KVM E2E Verified**: Self-contained test suite compiles a mock KVM shared library with `clang -O2 -Wall -Wextra -Werror -shared`, verifies exact ioctl request codes and `kvm_userspace_memory_region` layout on the C side, and executes a complete `vmm.machine.MicroVm` lifecycle (map -> vCPU -> MMIO/IO -> IRQ -> Hlt -> unmap -> destroy) plus `aarch64` `KVM_GET_ONE_REG`/`KVM_SET_ONE_REG`.
  > **Platform verification caveat**: Real Linux `/dev/kvm` hardware ioctl execution requires a Linux host with `/dev/kvm` access and is unrun on macOS/Windows hosts; non-Linux hosts verify the ABI, error paths, and full `MicroVm` lifecycle via the compiled C mock shared library.

## Usage

```toml
[dependencies]
kvm = { pkg = "lin-community/kvm", version = "^0.1.5" }
vmm = { pkg = "lin-community/vmm", version = "^0.3.0" }
```

```lin
import kvm
import vmm.backend as vmm_backend

fun OpenKvmVm() -> U32 ! vmm_backend.VmmError {
	var backend = kvm.KvmBackend.New()
	let cfg = vmm_backend.VmConfig.Default(vmm_backend.Arch.X86_64, 64u64 * 1024u64 * 1024u64)
	backend.CreateVm(cfg)
}
```

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on Apple Silicon (`aarch64-macos`, official `Lin 0.22.0`):

| Benchmark | `0.1.5` Median | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchKvmX86RegsRoundTrip` | `45.7 ns` | `0 B` | `0` |
| `BenchKvmEncodeMemoryFlags` | `4.3 ns` | `0 B` | `0` |
| `BenchKvmRunMmioDecodeAndComplete` | `19.7 ns` | `0 B` | `0` |

## Cross-Target Verification

Passes `lin check --deny-warnings --include-tests` (`0` warnings) across all 5 supported targets:
- `native`
- `x86_64-linux`
- `aarch64-linux`
- `x86_64-windows`
- `wasm32-wasi`

(`js-none` is unsupported upstream in `dynload 0.1.7` because `std.os` is unavailable on JS.)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

# kvm

[English](README.md) | 简体中文

面向 Linux `/dev/kvm` ioctl 接口的虚拟化后端，通过 `dynload >=0.1.7` 运行时动态桥接 `open`/`close`/`ioctl`/`mmap`/`munmap` 直接实现冻结的 `vmm.backend.HypervisorBackend` DIP 契约。要求 Lin `>=0.22.0`。

## 核心特性

- **严格 DIP 实现**：`KvmBackend` 直接实现 `vmm.backend.HypervisorBackend`（`vmm = "^0.3.0"`），无缝接入 `vmm.machine.MicroVm` 编排器。
- **精确 Linux 内核 UAPI 常量与二进制布局**：
  - 覆盖完整 ioctl 编号：`KVM_GET_API_VERSION (0xAE00)`、`KVM_CREATE_VM (0xAE01)`、`KVM_GET_VCPU_MMAP_SIZE (0xAE04)`、`KVM_SET_USER_MEMORY_REGION (0x4020AE46)`、`KVM_CREATE_VCPU (0xAE41)`、`KVM_CREATE_IRQCHIP (0xAE60)`、`KVM_IRQ_LINE (0x4008AE61)`、`KVM_RUN (0xAE80)`、`KVM_GET_REGS (0x8090AE81)`、`KVM_SET_REGS (0x4090AE82)`、`KVM_GET_ONE_REG (0x4010AEAB)`、`KVM_SET_ONE_REG (0x4010AEAC)`。
  - 精确 `@ReprC` 结构体（`KvmUserspaceMemoryRegion` 32 B、`KvmIrqLevel` 8 B、`KvmRegsX86` 144 B、`KvmOneReg` 16 B）全程按指针跨 FFI 传递，并按精确字节偏移读写 `kvm_run` 共享页处理 `KVM_EXIT_MMIO`、`KVM_EXIT_IO`、`KVM_EXIT_HLT`、`KVM_EXIT_SHUTDOWN`、`KVM_EXIT_IRQ_WINDOW_OPEN` 与 `KVM_EXIT_INTR`。
- **可移植动态桥接（`dynload >=0.1.7`）**：动态加载系统 `libc` 或通过 `KvmBackend.NewWithLibraryPath` / `LIN_KVM_LIB` 指定的 mock `.dylib`/`.so`，在非 Linux 宿主或缺少 `/dev/kvm` 时优雅返回不支持错误（`IsUnsupportedError(err) == true`）。
  > **Linux 零 libc 说明**：在 Linux 上，`ioctl` 目前通过 `dynload` 在运行时从 `libc.so.6`/musl 动态解析（因 Lin 零 libc Linux 运行时 `native_linux_sys.lin` 尚未导出 `ioctl`）。常规 Linux 宿主可正常使用；纯 `FROM scratch` 零 libc 容器需等待上游导出零 libc `ioctl`。
- **真实 `clang` Mock-KVM 端到端验证**：自包含测试套件使用 `clang -O2 -Wall -Wextra -Werror -shared` 编译 mock KVM 动态库，在 C 侧校验 ioctl 请求码与 `kvm_userspace_memory_region` 内存布局，并完整运行 `vmm.machine.MicroVm` 生命周期（映射内存 -> vCPU -> MMIO/IO -> IRQ -> Hlt -> 解除映射 -> 销毁）以及 `aarch64` `KVM_GET_ONE_REG`/`KVM_SET_ONE_REG`。
  > **平台验证说明**：真实 Linux `/dev/kvm` 硬件 ioctl 测试需要具备 `/dev/kvm` 权限的 Linux 宿主，在 macOS/Windows 上未执行；非 Linux 宿主通过编译的 C mock 动态库验证 ioctl ABI、错误路径与完整 `MicroVm` 生命周期。

## 使用示例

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

## 基准测试

在 Apple Silicon（`aarch64-macos`，官方 `Lin 0.22.0`）下运行 `lin bench --opt speed --time 100ms --samples 3 .` 实测结果：

| Benchmark | `0.1.5` 中位数 | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchKvmX86RegsRoundTrip` | `45.7 ns` | `0 B` | `0` |
| `BenchKvmEncodeMemoryFlags` | `4.3 ns` | `0 B` | `0` |
| `BenchKvmRunMmioDecodeAndComplete` | `19.7 ns` | `0 B` | `0` |

## 跨目标验证

以下 5 个受支持目标均以 `0` 警告通过 `lin check --deny-warnings --include-tests`：
- `native`
- `x86_64-linux`
- `aarch64-linux`
- `x86_64-windows`
- `wasm32-wasi`

（`js-none` 受上游 `dynload 0.1.7` 依赖 `std.os` 限制暂不支持。）

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。

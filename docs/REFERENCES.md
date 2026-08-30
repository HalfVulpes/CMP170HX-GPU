# Public references and acknowledgements

This project stands on public work by researchers, maintainers, reverse engineers, tool authors, and the CMP 170HX community. Thank you.

The notes below say how we used each source. A link is not an endorsement, and the linked authors do not necessarily endorse our work. “Reviewed” also does not mean that we accepted every technical claim.

No proprietary driver source, non-public function name, confidential path, firmware blob, key, or private document is reproduced in this repository.

## Foundational CMP 170HX research

| Project or publication | Credit | How it informed this work |
|---|---|---|
| [A Canary in the Crypto Mine: Defeating Stack Protection in a GPU Secure Coprocessor](https://doi.org/10.5281/zenodo.20916112) | Jon Pry; [Zenodo record 20916112](https://zenodo.org/records/20916112) | Public security-coprocessor memory model, exploit background, and the boundary between the disclosed primitive and later GSP questions |
| [Consensus-Protocol/cmp170hx](https://github.com/Consensus-Protocol/cmp170hx) | Consensus Protocol contributors | Broad technical wiki, evidence standards, [hardware overview](https://github.com/Consensus-Protocol/cmp170hx/blob/main/docs/hardware/overview.md), [ECC frontier](https://github.com/Consensus-Protocol/cmp170hx/blob/main/docs/frontier/ecc.md), and [PCIe Gen3/Gen4 frontier](https://github.com/Consensus-Protocol/cmp170hx/blob/main/docs/frontier/pcie-gen3-gen4.md) |
| [bayley/cmpunlocker](https://github.com/bayley/cmpunlocker) | Bayley and contributors | The working public CMP unlock baseline used before this Gen3 investigation; compute, memory, Gen2, and recovery context |
| [amoghmunikote/cmpunlocker — Gen3 branch](https://github.com/amoghmunikote/cmpunlocker/tree/Gen3) | Amogh Munikote and contributors | The most relevant public Gen3 experiment branch we reviewed; especially its 8 GB negative results and its distinct 10 GB repair-record path |
| [d3dx9/cmpunlocker — sec2-one-run-clean branch](https://github.com/d3dx9/cmpunlocker/tree/agent/sec2-one-run-clean) | d3dx9 and contributors | Public experimental transport/emulation ideas reviewed during our narrow security-coprocessor diagnostic design |
| [unlock-cmp-170hx](https://github.com/abobasixseven/unlock-cmp-170hx) | abobasixseven and contributors | Board-level PCIe-width modification and Gen2 x16 community evidence; width and generation are treated as separate problems |
| [170th Street](https://github.com/amoghmunikote/170th-Street) | Amogh Munikote and community contributors | Community hardware, modification, and usage background |

## VBIOS and firmware community material

| Project | Credit | How it was used |
|---|---|---|
| [GA100 VBIOS Comparison Table](https://gist.github.com/amoghmunikote/dafea7b6663c13edc28b33872f6e51be) | Amogh Munikote; forked from JRex286; the page also credits Petri Krohn and Cab for cryptanalysis/structure work | Valuable comparative ROM inventory and hypotheses. We independently checked the alleged PCIe-byte interpretation and do **not** treat those bytes as a demonstrated Gen3 control |
| [NVIDIA open-gpu-doc](https://github.com/NVIDIA/open-gpu-doc) | NVIDIA and contributors | Public hardware-interface documentation and naming context |
| [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware) | Linux kernel-firmware maintainers and firmware contributors | Public firmware packaging/provenance reference; no firmware is redistributed here |
| [Gaming-on-A100](https://github.com/InnovativeOSS117/Gaming-on-A100) | InnovativeOSS117 and contributors | Reviewed for A100/CMP platform and VBIOS context; not evidence for our Gen3 claim |
| [nvflashk](https://github.com/notfromstatefarm/nvflashk) | notfromstatefarm and contributors | Reviewed to understand public flash-tool boundaries. We did not use it to flash this research card |

## Public GPU source and reverse-engineering tools

| Project | Credit | How it was used |
|---|---|---|
| [NVIDIA open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules) | NVIDIA and open-module contributors | Public host/GSP interfaces, supported driver structure, and build context; the public [GSP host interface source](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c) was one focused reference |
| [envytools](https://github.com/envytools/envytools) | Envytools maintainers and the Nouveau reverse-engineering community | NVIDIA register/firmware tooling and decoder reference |
| [faucon](https://github.com/vbe0201/faucon) | vbe0201 and contributors | Public NVIDIA Falcon microprocessor analysis suite |
| [falcon-tools](https://github.com/CAmadeus/falcon-tools) | CAmadeus and contributors | Additional public Falcon v5 tooling and architecture reference |
| [pciutils](https://github.com/pciutils/pciutils) | Martin Mareš and pciutils contributors | <code>lspci</code>/<code>setpci</code> tooling and PCI configuration-space inspection |

## Academic and architecture background

| Publication | Credit | Relevance |
|---|---|---|
| [Blueprint, Bootstrap, and Bridge: A Security Look at NVIDIA GPU Confidential Computing](https://arxiv.org/abs/2507.02770) | Zhongshu Gu, Enriquillo Valdez, Salman Ahmed, Julian James Stephen, Michael Le, Hani Jamjoom, Shixuan Zhao, and Zhiqiang Lin | Public GSP/FSP/SEC2 architecture, secure boot, and host/GPU communication background |
| [MLSys 2026 slides for Blueprint, Bootstrap, and Bridge](https://mlsys.org/media/mlsys-2026/Slides/3741.pdf) | Zhongshu Gu and co-authors; MLSys | Concise presentation of the preceding architecture/security work |
| [Understanding the Security of Discrete GPUs](https://www.cs.utexas.edu/users/witchel/pubs/zhu17gpgpu-security.pdf) | Zhiting Zhu, Sangman Kim, Yuri Rozhanski, Yige Hu, Emmett Witchel, and Mark Silberstein; DOI [10.1145/3038228.3038233](https://doi.org/10.1145/3038228.3038233) | Background on privileged GPU processors, DMA, firmware, and the host-driver trust boundary |

## Official documentation

| Source | Credit | Relevance |
|---|---|---|
| [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html) | NVIDIA | Current/max PCIe generation and width semantics, health, and telemetry fields |
| [NVIDIA GPU Memory Error Management](https://docs.nvidia.com/deploy/a100-gpu-mem-error-mgmt/latest/) and its [user-visible statistics](https://docs.nvidia.com/deploy/a100-gpu-mem-error-mgmt/latest/user-visible-statistics.html) | NVIDIA | A100-class ECC, row-remapping, and recovery semantics used to avoid false ECC claims |
| [NVIDIA Xid Error documentation](https://docs.nvidia.com/deploy/xid-errors/index.html) | NVIDIA | GPU error classification used in health gates |
| [NVIDIA A100 product page](https://www.nvidia.com/en-us/data-center/a100/), the [regional page used in the original report](https://www.nvidia.com/es-la/data-center/a100/), and [A100 data sheet](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet.pdf) | NVIDIA | Public GA100/A100 product and performance context |
| [NVIDIA open-kernel-module installation guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/610/kernel-modules.html) and [Ubuntu driver guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/ubuntu.html) | NVIDIA | Supported surrounding driver-installation context; the CMP modifications themselves remain community work |
| [GIGABYTE G292-Z45 support page](https://www.gigabyte.com/us/Enterprise/GPU-Server/G292-Z45-rev-A00) | GIGABYTE | Public platform, BIOS, firmware, and manual source for the host-side context |
| [DMTF Redfish](https://www.dmtf.org/standards/redfish) | DMTF Redfish Forum | Out-of-band management model and API semantics |

## Recovery, validation, and lab tooling

| Project | Credit | Use in the broader private lab process |
|---|---|---|
| [ipmitool](https://github.com/ipmitool/ipmitool) | ipmitool maintainers and contributors | IPMI power, watchdog, and serial-over-LAN control |
| [SystemRescue](https://www.system-rescue.org/) | SystemRescue maintainers | Basis for an offline recovery medium; no modified image is published here |
| [QEMU](https://www.qemu.org/) | QEMU project contributors | Offline boot-path and interruption-state testing |
| [TianoCore EDK II / OVMF](https://github.com/tianocore/edk2/tree/master/OvmfPkg) | TianoCore/EDK II contributors | UEFI virtual-machine boot validation |
| [NVIDIA nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | NVIDIA and contributors | GPU transfer-bandwidth validation |
| [cuda_memtest](https://github.com/ComputationalRadiationPhysics/cuda_memtest) | ComputationalRadiationPhysics and upstream contributors | Memory-correctness stress testing |
| [gpu-burn](https://github.com/wilicc/gpu-burn) | wilicc and contributors | Bounded CUDA stress testing |
| [170tune](https://github.com/cachenetics/170tune) | cachenetics and contributors | Reviewed as a later tuning/qualification harness; not used to establish the Gen3 capability claim |

## Public performance background

These sources supported the broader baseline/performance report, not the central Gen3 fuse conclusion:

- Caleb Yenusah’s [A100 SXM4 WMMA/cuBLAS study](https://yencal.github.io/gpu-hgemm-wmma/).
- dhy2000’s [public A100 80 GB PCIe cuBLAS result and source](https://gist.github.com/dhy2000/b818d7ccf50a8025d86de860344e2194).
- NVIDIA’s [cuSPARSELt structured-sparsity article](https://developer.nvidia.com/blog/exploiting-ampere-structured-sparsity-with-cusparselt/).

## Other public CMP ecosystem projects reviewed

These were part of the broader project survey, but they are not primary evidence for the fuse predicate or the 501-attempt result:

- [ComfyUI-CMP-Extention](https://github.com/eastmoe/ComfyUI-CMP-Extention) and [cmp_ext](https://github.com/eastmoe/cmp_ext), by eastmoe and contributors.
- [CMP-170HX-SGLang-Qwen3.6-Benchmarks](https://github.com/Ciender/CMP-170HX-SGLang-Qwen3.6-Benchmarks), by Ciender and contributors.

## Credit corrections

If we missed a contributor, mischaracterized how a source was used, or linked the wrong canonical upstream, please open a documentation issue. Attribution corrections do not require agreement with our technical conclusions.

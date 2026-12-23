# Архитектура аппаратных средств

В репозитории собраны конспекты занятий, домашние и контрольные работы по предмету **«Архитектура аппаратных средств»**.

## Оглавление

| Занятие | Конспект | Домашняя работа |
| --- | --- | --- |
| 1 | [Компьютерные основы: представление данных](lesson_01/class/computer-fundamentals.md) | [Таблицы истинности логических выражений](lesson_01/hw/hw_01.md) |
| 2 | [Логические элементы и сумматор](lesson_02/class/logic-gates-and-adder.md) | [Преобразование логических схем и формул](lesson_02/hw/hw_02.md) |
| 3 | [Процессор: теория](lesson_03/class/processor-theory.md) | — |
| 4 | [Рабочий цикл процессора](lesson_04/class/processor-instruction-cycle.md) | — |
| 5 | [Память и управление памятью](lesson_05/class/memory-and-memory-management.md) | [Сегментно-страничная архитектура](lesson_05/hw/hw.md) |
| 6 | — | [HDD, SSD и оперативная память](lesson_06/hw/hw.md) |
| 7 | [Материнская плата](lesson_07/class/motherboard.md) | [Сборка и диагностика ПК](lesson_07/hw/hw.md) |
| 8 | — | [Устройство видеокарты и пропускная способность VRAM](lesson_08/hw/hw.md) |
| 9 | — | [Блок питания и система охлаждения ПК](lesson_09/hw/hw.md) |
| 10 | [Практика BIOS/UEFI](lesson_10/class/uefi-practice.md) | [Практические задания по BIOS/UEFI](lesson_10/hw/hw.md) |
| 11 | [Аппаратная виртуализация](lesson_11/class/hardware-virtualization.md) | [Аппаратная виртуализация](lesson_11/hw/Аппаратная%20виртуализация.md) |
| 12 | [Системы ввода-вывода и интерфейсы](lesson_12/class/io-systems-and-interfaces.md), [Практические задания](lesson_12/class/class.md) | [Интерфейсы передачи данных](lesson_12/hw/hw.md) |

## Контрольные работы

- [Контрольная работа № 1](control-test/control-test-01.md)
- [Контрольная работа № 2](control-test/control-test-02.md)
- [Зачёт, билет № 9](control-test/bilet-9.md)

## Структура

```text
├── .github/
│   ├── assets/
│   │   ├── lesson_01/
│   │   │   └── class/
│   │   │       ├── bits-slide-07-memory.png
│   │   │       ├── bits-slide-10-byte-order.png
│   │   │       ├── bits-slide-17-bitwise-operations.png
│   │   │       ├── bits-slide-21-shifts.png
│   │   │       ├── bits-slide-32-signed-unsigned.png
│   │   │       ├── bits-slide-36-sign-extension.png
│   │   │       └── bits-slide-40-addition.png
│   │   ├── lesson_02/
│   │   │   ├── class/
│   │   │   │   ├── and-gate.png
│   │   │   │   ├── circuit-building-steps.png
│   │   │   │   ├── logic-elements.png
│   │   │   │   ├── multi-bit-adder.png
│   │   │   │   ├── not-gate.png
│   │   │   │   ├── one-bit-adder.png
│   │   │   │   ├── or-gate.png
│   │   │   │   ├── trigger.png
│   │   │   │   └── xor-gate.png
│   │   │   └── hw/
│   │   │       ├── scheme_01.png
│   │   │       ├── scheme_02.png
│   │   │       ├── scheme_03.png
│   │   │       └── scheme_04.png
│   │   ├── lesson_03/
│   │   │   ├── 8086-address-space.png
│   │   │   ├── 8086-flags-register.png
│   │   │   ├── 8086-instruction-formats.png
│   │   │   ├── 8086-memory-segments.png
│   │   │   ├── accumulator-architecture.png
│   │   │   ├── alu-circuit-diagram.png
│   │   │   ├── alu-operation-selection.png
│   │   │   ├── arithmetic-right-shift.png
│   │   │   ├── bus-datapath-types.png
│   │   │   ├── call-and-return-stack.png
│   │   │   ├── control-unit-model.png
│   │   │   ├── eight-bit-alu.png
│   │   │   ├── full-two-operand-instruction-format.png
│   │   │   ├── gate-and-test-microinstruction-formats.png
│   │   │   ├── hardwired-control-unit.png
│   │   │   ├── ibm-pc-memory-map.png
│   │   │   ├── instruction-pipelining.png
│   │   │   ├── instruction-set-architecture-classification.png
│   │   │   ├── intel-8086-architecture.png
│   │   │   ├── microprocessor-external-signals.png
│   │   │   ├── microprogram-memory-addressing.png
│   │   │   ├── microprogrammed-control-unit.png
│   │   │   ├── multiplexer-and-strobes.png
│   │   │   ├── offset-and-physical-address-calculation.png
│   │   │   ├── prefixes-and-addressing-byte.png
│   │   │   ├── processor-structure.png
│   │   │   ├── register-based-hardware-stack.png
│   │   │   ├── register-data-transfer.png
│   │   │   ├── register-file.png
│   │   │   ├── rotate-operation-circuits.png
│   │   │   ├── segment-address-and-offset.png
│   │   │   ├── stack-implementation-types.png
│   │   │   ├── subroutine-call-and-return.png
│   │   │   ├── subroutine-disassembly.png
│   │   │   ├── three-bus-datapath.png
│   │   │   ├── three-bus-processor-control-gates.png
│   │   │   ├── three-internal-bus-processor.png
│   │   │   ├── transfer-shift-and-add.png
│   │   │   ├── von-neumann-datapath.png
│   │   │   └── x86-stack-frame.png
│   │   ├── lesson_04/
│   │   │   ├── addition-result-in-accumulator.png
│   │   │   ├── alu-operation-execution.png
│   │   │   ├── alu-status-and-interrupt-flags.png
│   │   │   ├── binary-number-representation.png
│   │   │   ├── branch-mask-and-result-status.png
│   │   │   ├── branch-mask-check.png
│   │   │   ├── conditional-branch-circuit.png
│   │   │   ├── control-signal-sequence.png
│   │   │   ├── control-unit-signals.png
│   │   │   ├── first-operand-fetch.png
│   │   │   ├── instruction-fetch.png
│   │   │   ├── km1816ve51-arithmetic-instructions.png
│   │   │   ├── masked-conditional-branch-algorithm.png
│   │   │   ├── memory-read-and-write.png
│   │   │   ├── operands-in-alu-registers.png
│   │   │   ├── processor-external-pins.png
│   │   │   ├── processor-memory-system-bus.png
│   │   │   ├── processor-set-and-reset.png
│   │   │   ├── program-counter-advance.png
│   │   │   ├── result-status-and-flags-save.png
│   │   │   ├── result-write-to-memory.png
│   │   │   ├── second-operand-fetch.png
│   │   │   ├── simplified-processor-and-memory-diagram.png
│   │   │   ├── stack-and-interrupt-vector-table.png
│   │   │   ├── sum-write-and-next-instruction.png
│   │   │   ├── three-byte-instruction-load.png
│   │   │   └── two-address-instruction-format.png
│   │   ├── lesson_05/
│   │   │   ├── cache-structure.png
│   │   │   ├── cmos-and-battery.png
│   │   │   ├── dynamic-memory-mapping.png
│   │   │   ├── dynamic-partitions.png
│   │   │   ├── fixed-partitions.png
│   │   │   ├── hard-disk-drive.png
│   │   │   ├── memory-allocation-methods.png
│   │   │   ├── memory-compaction.png
│   │   │   ├── memory-hierarchy.png
│   │   │   ├── overlay-structure.png
│   │   │   ├── page-address-translation.png
│   │   │   ├── process-page-tables.png
│   │   │   ├── ram-modules.png
│   │   │   ├── rom-chip.png
│   │   │   ├── segment-address-translation.png
│   │   │   ├── segmented-paging-diagram.png
│   │   │   ├── segmented-paging.png
│   │   │   ├── shared-segments.png
│   │   │   ├── single-program-memory-layout.png
│   │   │   ├── storage-device-types.png
│   │   │   ├── system-bus-data-transfer.png
│   │   │   ├── tape-drive.png
│   │   │   ├── usb-flash-drive.png
│   │   │   ├── virtual-address-translation.png
│   │   │   └── von-neumann-architecture.png
│   │   ├── lesson_07/
│   │   │   ├── motherboard-components.svg
│   │   │   └── motherboard-connectors.svg
│   │   ├── lesson_10/
│   │   │   ├── 01-main.png
│   │   │   ├── 02-boot-order.png
│   │   │   ├── 03-secure-boot.png
│   │   │   ├── 04-supervisor-password.png
│   │   │   ├── 05-factory-defaults.png
│   │   │   ├── 06-always-on-usb.png
│   │   │   ├── 07-storage-menu.png
│   │   │   ├── 08-f12-option.png
│   │   │   ├── 09-event-log.png
│   │   │   ├── 10-save-and-exit.png
│   │   │   └── hw/
│   │   │       ├── 01-virtualization.jpg
│   │   │       ├── 02-tpm.jpg
│   │   │       ├── 03-thinkpad-power.jpg
│   │   │       ├── 04-secure-boot.jpg
│   │   │       ├── 05a-thinkpad-startup.jpg
│   │   │       ├── 06-password.jpg
│   │   │       ├── 07a-thinkpad-config.jpg
│   │   │       ├── 08-main.jpg
│   │   │       ├── 09a-thinkpad-defaults.jpg
│   │   │       └── 10a-save-and-exit.jpg
│   │   ├── lesson_11/
│   │   │   ├── before-and-after-vt-x.png
│   │   │   ├── guest-memory-and-reclaim.svg
│   │   │   ├── host-and-guest-systems.png
│   │   │   ├── hyper-threading-layers.png
│   │   │   ├── hypervisor-resource-sharing.png
│   │   │   ├── hypervisor-types.svg
│   │   │   ├── ia32-address-translation.png
│   │   │   ├── ia32-guest-privilege-levels.png
│   │   │   ├── iommu-dma-isolation.svg
│   │   │   ├── mediated-device-access.png
│   │   │   ├── multitasking-layers.png
│   │   │   ├── nested-address-translation.svg
│   │   │   ├── physical-resource-partitioning.png
│   │   │   ├── ring-aliasing.png
│   │   │   ├── ring-deprivileging-models.png
│   │   │   ├── segment-descriptor-screenshot.png
│   │   │   ├── segment-privilege-check.png
│   │   │   ├── segment-selectors.png
│   │   │   ├── server-consolidation.png
│   │   │   ├── time-multiplexing.png
│   │   │   ├── vcpu-scheduling.svg
│   │   │   ├── virtual-disk-paths.svg
│   │   │   ├── virtual-machine-stack.png
│   │   │   ├── virtual-network-paths.svg
│   │   │   ├── virtualization-overview.svg
│   │   │   ├── vm-and-container-stacks.svg
│   │   │   ├── vmcs-layout.png
│   │   │   ├── vmware-virtual-machines.png
│   │   │   ├── vmx-entry-exit.png
│   │   │   ├── vmx-lifecycle.png
│   │   │   ├── vmx-root-non-root.svg
│   │   │   ├── vt-x-protection-modes.png
│   │   │   └── x86-protection-rings.png
│   │   └── lesson_12/
│   │       ├── asynchronous-bus-timing.png
│   │       ├── asynchronous-handshake.png
│   │       ├── asynchronous-parallel-transfer.png
│   │       ├── asynchronous-serial-character.png
│   │       ├── bus-arbitration-timing.png
│   │       ├── bus-architecture-evolution.png
│   │       ├── bus-transfer-delays.png
│   │       ├── byte-oriented-frame.png
│   │       ├── centronics-strobe-and-ack.png
│   │       ├── computer-io-overview.png
│   │       ├── computer-io-peripherals.png
│   │       ├── connection-oriented-transfer.png
│   │       ├── cpu-peripheral-connection.png
│   │       ├── hierarchical-bus-arbitration.png
│   │       ├── historical-pc-bus-layout.png
│   │       ├── initiator-and-target.png
│   │       ├── interface-topologies.png
│   │       ├── interrupt-request-timing.png
│   │       ├── interrupt-selection.png
│   │       ├── io-controller-registers.png
│   │       ├── io-device-blocks.png
│   │       ├── io-system-blocks.png
│   │       ├── io-system-structures-slide.png
│   │       ├── io-system-structures.png
│   │       ├── lpt-ecp-transfer-timing.png
│   │       ├── lpt-epp-write-cycle.png
│   │       ├── module-interconnect-topologies.png
│   │       ├── multiplexed-bus-read-write.png
│   │       ├── pci-bus-architecture.png
│   │       ├── pci-command-codes.png
│   │       ├── pci-transaction-phases.png
│   │       ├── peripheral-interfaces-overview.png
│   │       ├── peripheral-port-read-write.png
│   │       ├── rs232-asynchronous-frame.png
│   │       ├── rs232-hardware-flow-control.png
│   │       ├── rs232-null-modem.png
│   │       ├── rs232-xon-xoff.png
│   │       ├── serial-clock-recovery.png
│   │       ├── serial-synchronization.png
│   │       ├── synchronous-parallel-transfer.png
│   │       ├── synchronous-timing-formula.png
│   │       ├── synchronous-timing-formula.wmf
│   │       ├── three-bus-read-write.png
│   │       ├── usb-cable-wiring.png
│   │       ├── usb-control-transfer-stages.png
│   │       ├── usb-data-bit-order.png
│   │       ├── usb-data-packet.png
│   │       ├── usb-device-address-field.png
│   │       ├── usb-endpoint-field.png
│   │       ├── usb-endpoints-and-pipes.png
│   │       ├── usb-frame-timeline.png
│   │       ├── usb-handshake-packet.png
│   │       ├── usb-host-device-layers.png
│   │       ├── usb-host-to-device.png
│   │       ├── usb-hub-structure.png
│   │       ├── usb-in-out-transactions.png
│   │       ├── usb-interrupt-transaction.png
│   │       ├── usb-nrzi-encoding.png
│   │       ├── usb-pid-field.png
│   │       ├── usb-setup-transaction.png
│   │       ├── usb-sof-packet.png
│   │       ├── usb-tiered-star-topology.png
│   │       ├── usb-token-packet.png
│   │       ├── usb-transaction-slide-101.png
│   │       └── usb-transfer-types-reference.png
│   └── src/
│       ├── .gitkeep
│       └── lesson_01/
│           └── hw.py
├── .gitignore
├── control-test/
│   ├── control-test-01.md
│   └── control-test-02.md
├── lesson_01/
│   ├── class/
│   │   └── computer-fundamentals.md
│   └── hw/
│       └── hw_01.md
├── lesson_02/
│   ├── class/
│   │   └── logic-gates-and-adder.md
│   └── hw/
│       └── hw_02.md
├── lesson_03/
│   ├── class/
│   │   └── processor-theory.md
│   └── hw/
│       └── .gitkeep
├── lesson_04/
│   ├── class/
│   │   └── processor-instruction-cycle.md
│   └── hw/
│       └── .gitkeep
├── lesson_05/
│   ├── class/
│   │   └── memory-and-memory-management.md
│   └── hw/
│       └── hw.md
├── lesson_06/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw.md
├── lesson_07/
│   ├── class/
│   │   └── motherboard.md
│   └── hw/
│       └── hw.md
├── lesson_08/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw.md
├── lesson_09/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw.md
├── lesson_10/
│   ├── class/
│   │   └── uefi-practice.md
│   └── hw/
│       └── hw.md
├── lesson_11/
│   ├── class/
│   │   └── hardware-virtualization.md
│   └── hw/
│       └── Аппаратная виртуализация.md
├── lesson_12/
│   ├── class/
│   │   ├── class.md
│   │   └── io-systems-and-interfaces.md
│   └── hw/
│       └── hw.md
├── LICENSE.md
└── README.md
```

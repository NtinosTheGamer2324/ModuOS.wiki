# Device Drivers

ModuOS includes drivers for essential hardware components.

## Driver Architecture

```
┌────────────────────────────────────────┐
│        Kernel Subsystems               │
└────────────┬───────────────────────────┘
             │
┌────────────▼───────────────────────────┐
│        Device Drivers                  │
│  ┌──────────┐  ┌──────────┐            │
│  │ Storage  │  │ Graphics │            │
│  │ ATA/AHCI │  │   VGA    │            │
│  └────┬─────┘  └────┬─────┘            │
│  ┌────▼─────┐  ┌────▼─────┐            │
│  │  Input   │  │  System  │            │
│  │   PS/2   │  │ PCI/ACPI │            │
│  └──────────┘  └──────────┘            │
└────────────┬───────────────────────────┘
             │
      Hardware Access
```

## Driver Categories

### Storage Drivers
- **ATA/ATAPI**: IDE drives and CD-ROMs (PIO)
- **AHCI/SATA**: Modern SATA controllers (DMA via PRDT)
- **SQRM DRIVE modules**: Third-party block devices registered through `block_register()`
- **vDrive**: Virtual drive abstraction over all of the above

### Graphics Drivers
- **VGA**: Text mode (80x25) fallback
- **SQRM GPU modules**: Framebuffer graphics drivers (MVC3 / NodGL, QXL, VMSVGA, MD VGA)

### Input Drivers
- **PS/2**: Keyboard and mouse
- **USB HID**: Keyboard and mouse through the `uuhci`/`usbmaster` SQRM stack

### System Drivers
- **PCI**: Device enumeration
- **ACPI**: Power management and interrupt routing
- **APIC/IOAPIC**: Interrupt delivery
- **RTC**: Real-time clock

## Next Steps

- [Driver API](Driver-API.md) - includes SQRM third‑party module SDK
- [Storage Drivers](Storage-Drivers.md) - Disk access
- [PCI Subsystem](PCI-Subsystem.md) - Device discovery

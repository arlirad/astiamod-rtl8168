# astiamod-rtl8168

Realtek RTL8168 Ethernet driver module for Astia. The module matches the
RTL8168 PCI function, brings up the controller, and registers its netdev with
the Astia network stack.

## Building

Standalone against an Astia kernel checkout:

    ASTIA_KERNEL_SOURCE_DIR=../astiakrn ./build.sh

Host unit tests:

    ASTIA_KERNEL_SOURCE_DIR=../astiakrn tests/host.sh

The module depends on `eth`, `ip`, `udp`, and `tcp`.

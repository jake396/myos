# Operating System from Scratch
*A complete bare-metal OS built from scratch, implementing memory management, multitasking, device drivers, graphics, system calls, and a minimal networking stack.*

---

## 🚀 Features
- **Bootable in VirtualBox/QEMU**
- **Memory Management:** segmentation, **GDT**, heap (dynamic allocation)
- **Interrupts:** hardware & software ISR/IDT handling
- **Hardware I/O:** port I/O, **keyboard** & **mouse** drivers, **PCI** enumeration via **BARs**
- **Graphics:** **VGA** graphics mode
- **Multitasking:** task switching & basic scheduling
- **Networking:** Ethernet frames, **ARP**, **IPv4**
- **Syscalls:** POSIX-style system call surface (selected calls)

---

## 🛠 Tech Stack
**Languages:** C++, x86 Assembly  
**Build Tools:** GCC (i386), LD  
**Emulators/VM:** VirtualBox  
**Other:** Git




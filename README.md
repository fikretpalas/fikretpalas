# Fikret Palas

### Embedded Systems · CNC Motion Control · Industrial Software

I develop software for real-world machines, combining hands-on industrial experience with embedded firmware, CNC motion control and PC-side integration.

My work focuses on the connection between **microcontrollers, motion-control hardware and machine-control software**. I have built a CNC controller project with embedded firmware and a Mach3 plugin, and independently documented the USB HID communication of the RNR ECO MOTION 2.0 motion card from observed USB traffic and Mach3 testing.

**Looking for roles as:** Embedded Firmware Developer · CNC Software Developer · Motion Control Developer · Industrial Automation Software Developer

**Location:** Türkiye · Open to international and remote opportunities

---

## Core technical areas

| Area                            | Technologies / topics                                       |
| ------------------------------- | ----------------------------------------------------------- |
| Embedded development            | STM32, STM32CubeIDE                                         |
| Firmware development            | C/C++, timers, interrupts, step generation                  |
| CNC and motion control          | Mach3 plugin development, DDA step generation, axis control |
| PC-side development             | Lazarus, Free Pascal, Win32 API                             |
| Device communication            | USB, USB HID, serial communication, custom packet formats   |
| CNC I/O                         | Limit, Probe, E-Stop, input/output state handling           |
| PCB design                      | KiCad                                                       |
| Technical drawing & 3D modeling | AutoCAD, Blender                                            |

---

## Selected engineering projects

### 1. SafCNC — CNC motion controller and Mach3 integration

A personal CNC control-system project combining microcontroller firmware with a custom Mach3 plugin.

- 3-axis DDA step generation.
- Timer-interrupt-based step generation (32 kHz, as documented for the project).
- Custom USB communication between the controller and PC software.
- Packet sequence and 16-bit checksum handling.
- Communication watchdog and motion buffering.
- Multithreaded USB communication in the PC-side plugin.
- Limit, Probe and E-Stop handling.

**Source code:** [Arduino firmware](https://github.com/fikretpalas/SafCNC_Arduino) · [Mach3 plugin (English)](https://github.com/fikretpalas/SafCNC_Mach3Plugin_en) · [Mach3 plugin (Türkçe)](https://github.com/fikretpalas/SafCNC_Mach3Plugin_tr)

### 2. RNR ECO MOTION 2.0 — USB HID protocol analysis

An independent interoperability study of a commercial CNC motion card. I observed its USB traffic with Device Monitoring Studio while operating it with Mach3, then documented the HID report structure, packet fields and command flow. The goal is to use these findings to develop independent CNC control software that can communicate with the existing hardware.

[![RNR ECO MOTION 2.0 motion controller board](https://github.com/fikretpalas/rnr-eco-motion-2.0/raw/main/images/card.jpg)](https://github.com/fikretpalas/rnr-eco-motion-2.0)

- USB device and HID descriptor identification.
- Input and output report layouts, lengths and byte offsets.
- Little-endian coordinate and state-field decoding.
- Command mapping for connection, idle, motion, jog, homing, probing, spindle and disconnect operations.
- Packet sequence handling with Pascal examples.
- English and Turkish technical documentation with packet diagrams.

**Technical report:** [English](https://github.com/fikretpalas/rnr-eco-motion-2.0/blob/main/README.md) · [Türkçe](https://github.com/fikretpalas/rnr-eco-motion-2.0/blob/main/README.tr.md)

*Unofficial, independent analysis based on observed USB traffic and Mach3 tests; not affiliated with the card manufacturer. The report separates observed behavior from items that remain unverified.*

---

## Professional background

- CNC cutting-machine operation in shipyard environments.
- Engine-room experience aboard commercial vessels (merchant ships).
- Embedded firmware, CNC motion-control and PC-side plugin development.
- Hardware/software integration and technical documentation.

This practical background helps me approach software from the perspective of the machine, its signals and its operating environment, not only from the PC side.

## Education

**Uludağ University** — Associate Degree, Air Conditioning and Refrigeration Technology

---

## Contact

**Email:** [safcnc@tutamail.com](mailto:safcnc@tutamail.com)  
**GitHub:** [github.com/fikretpalas](https://github.com/fikretpalas)

---

## Türkçe

Gerçek makineler için gömülü yazılım, CNC hareket kontrolü ve bilgisayar tarafı entegrasyon yazılımları geliştiriyorum.

Mikrodenetleyiciler, hareket kontrol donanımları ve makine kontrol yazılımları arasındaki entegrasyona odaklanıyorum. SafCNC projesinde firmware ve Mach3 eklentisi geliştirdim. Ayrıca RNR ECO MOTION 2.0 CNC kartının USB HID haberleşmesini, USB trafiğini gözlemleyerek ve Mach3 ile test ederek analiz edip belgeledim.

**İlgilendiğim pozisyonlar:** Gömülü Yazılım Geliştirici, Firmware Developer, CNC Yazılım Geliştirici, Motion Control Developer, Endüstriyel Otomasyon Yazılım Geliştirici.

**Teknik alanlarım:**

- STM32 ve STM32CubeIDE tabanlı gömülü yazılım; C/C++, timer, interrupt ve step üretimi.
- CNC hareket kontrolü ve Mach3 eklenti geliştirme.
- Lazarus, Free Pascal ve Win32 API.
- USB / USB HID ve özel haberleşme protokolleri.
- Limit, Probe, E-Stop ve dijital giriş/çıkış yönetimi.
- PCB tasarımı: KiCad. Teknik çizim ve 3D modelleme: AutoCAD, Blender.

Ticari gemilerde makine dairesi deneyimim ve tersanelerdeki CNC saha tecrübem, endüstriyel makinelerin çalışma koşullarını anlamama katkı sağlıyor.

Türkiye'deki ve uluslararası iş fırsatlarına açığım.

**İletişim:** [safcnc@tutamail.com](mailto:safcnc@tutamail.com)

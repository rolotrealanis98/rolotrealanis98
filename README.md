# Hey, I'm Rolando

I reverse-engineer pro audio hardware and write Linux kernel drivers for gear that was never meant to run on Linux.

## Open Apollo

I'm building [**Open Apollo**](https://github.com/rolotrealanis98/open-apollo) — an open-source Linux driver and mixer engine for **Universal Audio Apollo** Thunderbolt audio interfaces.

Universal Audio doesn't ship Linux support. So I'm writing it from scratch: reverse-engineering the hardware protocol, building a PCIe kernel module, and wiring it into the Linux audio stack.

**What's working today:**
- Full-duplex recording and playback at all sample rates (44.1k–192k)
- Preamp control (gain, phantom power, pad, Hi-Z)
- PipeWire integration with automatic virtual device mapping
- Mixer daemon with TCP/WebSocket control (Console-compatible protocol)
- DSP monitor routing, metering, and hardware readback

**Built with:** C (kernel module), Python (mixer daemon), ALSA, PipeWire, Thunderbolt/PCIe

## What I'm Into

- Linux kernel development and PCIe device drivers
- Pro audio and DSP signal processing
- Hardware reverse engineering (DTrace, IOKit, protocol captures)
- Home automation and self-hosting

---

*Orlando, FL*

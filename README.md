# led_switch_pcb_kicad
A simple PCB design for a led circuit with the power control using a switch in PCB KiCad.
# LED + Switch PCB in KiCad

Building a small PCB for an LED circuit with a switch in KiCad. Using this repo to keep a real commit trail of what I've wired, routed, or gotten stuck on so far.

## What I'm Building
A switched LED circuit with a current-limiting resistor so the LED doesn't burn out.

- **Power input:** [fill in, e.g., 5V USB / 3.3V / 9V]
- **Switch:** [fill in, e.g., tactile button / slide switch]
- **LED:** [fill in, e.g., 5mm through-hole / 0805 SMD]
- **Resistor:** [fill in, e.g., 330 Ω]
- **Power header / connector:** [fill in if using one, or delete this line]

## Where Things Stand
- [x] Put the circuit together in the schematic editor
- [x] Ran ERC and assigned footprints
- [ ] Routed traces on the PCB
- [ ] Passed DRC without errors
- [ ] Generated Gerbers

## Screenshots
Dropping PNGs in `docs/images/` so I (and anyone else) can look at the board without opening KiCad:
- `docs/images/schematic.png`
- `docs/images/pcb_3d.png`

## Files
- `hardware/led_switch/` — KiCad project (`.kicad_pro`), schematic (`.kicad_sch`), and layout (`.kicad_pcb`)
- `docs/images/` — screenshots of the schematic and board

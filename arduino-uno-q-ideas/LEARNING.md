# Learning Path + Portfolio Guide

Goal: by the end, you can say "I designed the circuit, wrote the firmware and the Python, trained the model, and measured how well it works." That sentence is what makes a robotics or embedded portfolio stand out. Using Bricks is fine. The **Do by hand** steps in [easy/](easy/README.md), [medium/](medium/README.md) and [hard/](hard/README.md) are what prove you understand what's under them.

All advice here is my own judgment, not sourced.

## Skills map
| Skill | Learn it in | How you'll know you've got it |
|---|---|---|
| Arduino C++ (setup/loop, `millis()` timing, no `delay()`) | E1, E2 | Your sketch reads a sensor and blinks an LED at different rates at once |
| Python on Linux (callbacks, JSON, SQLite) | E1, M1 | You can log data and query "how many birds yesterday?" |
| Bridge / RPC between two processors | E2, M2 | You can explain who calls whom, and what happens if Python is slow |
| Digital buses: I2C, plus GPIO/PWM | E2, H1 | You can read a register from a datasheet and get the right value |
| Analog sensing + calibration | M2 | Your scale is within a few grams of a known weight |
| Power: voltage, current, separate motor supply | H1 | Motors don't reset the board when they start |
| Control loops (PID) | H1 | You can show a plot of the rover steering error settling to zero |
| ML: data, training, test split, metrics | M1, H2 | You report accuracy / precision / recall on data the model never saw |
| Edge AI limits (RAM, latency, frame rate) | M1, H1 | You can say how many frames per second each model runs on the UNO Q |

## Hardware basics to learn first (1–2 weeks, alongside E1/E2)
- **Ohm's law and LEDs.** Why every LED needs a resistor. Light one from a GPIO pin.
- **Logic levels.** Check what voltage the UNO Q's pins use before you connect any 5 V module. Read the pinout in the official docs.
- **Pull-up resistors and buttons.** Wire a button; see why it "floats" without one.
- **I2C.** Addresses, SDA/SCL, why Qwiic is just I2C on a plug.
- **PWM.** Dim an LED, then drive a motor speed with the same idea.
- **Power budget.** Add up how much current each part draws. Motors get their own supply.
- **Tools worth owning:** a cheap multimeter (biggest single upgrade), breadboard, jumper wires, a small resistor/LED kit. Later: a soldering iron.

Good free resources: Arduino docs and the App Lab examples repo (read the code, not just run it); SparkFun and Adafruit "learn" tutorials on I2C, PWM and load cells; Edge Impulse's own getting-started tutorials. Check whether Colby's CS or physics departments, or a campus makerspace, lend multimeters, soldering stations and 3D printers.

## Turn each build into a portfolio piece
For every project, one GitHub repo (or one folder in a projects repo) with:
1. **A 30–60 s demo video or GIF** at the top of the README. Most people only watch this.
2. **What it does and why** — one paragraph. Tie it to a real problem (e.g. "Maine nursing homes are short-staffed; this is a privacy-first fall alert").
3. **System diagram** — sensor → MCU → Bridge → Python → model → alert. Draw it in draw.io or Excalidraw.
4. **Wiring diagram** — Fritzing for breadboard builds; KiCad if you design a PCB (a huge plus for hardware roles).
5. **Your code**, split cleanly: `sketch/`, `python/`, `model/`. Mark which parts you wrote vs. which came from Arduino examples.
6. **Results with numbers** — accuracy, false alarms per hour, frames per second, grams of error. Numbers make it look like engineering, not a craft project.
7. **What broke and how you fixed it.** Interviewers love this section.
8. **Photos of the build**, including the messy prototype.

## Levels to aim for
| Level | Looks like | Example |
|---|---|---|
| Starter | Ran an example, changed it | E1 with your own icons |
| Solid | Own circuit + own code + an AI model you trained | M1 with your own species dataset |
| Standout | Above, plus measured results, a custom enclosure or PCB, and a real user tested it | H2 tested with a partner, with a false-alarm report |

## Where to show it
- GitHub (pinned repos) + a simple personal site linking each project.
- Colby: student research symposiums and Davis Institute for AI events. Check what is open to your class year.
- Hackathons and Hackster.io / Arduino Project Hub write-ups (public, searchable, recruiters see them).
- Link each project back to this repo's research. "I studied the market, then built a prototype" is a strong story for internships and grants.

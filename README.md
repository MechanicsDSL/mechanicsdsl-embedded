<p align="center">
  <img src="https://raw.githubusercontent.com/MechanicsDSL/mechanicsdsl/main/docs/images/logo.png" alt="MechanicsDSL logo" width="360">
</p>

<h1 align="center">mechanicsdsl-embedded</h1>

<p align="center"><em>From a Lagrangian to code for Arduino, Raspberry Pi, Cortex-M and embedded Rust.</em></p>

<p align="center">
  <a href="https://pypi.org/project/mechanicsdsl-embedded/"><img src="https://img.shields.io/pypi/v/mechanicsdsl-embedded" alt="PyPI version"></a>
  <a href="https://github.com/MechanicsDSL/mechanicsdsl-embedded/actions/workflows/ci.yml"><img src="https://github.com/MechanicsDSL/mechanicsdsl-embedded/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License"></a>
  <a href="https://doi.org/10.5281/zenodo.17771023"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.17771023.svg" alt="DOI"></a>
</p>

Write a physical system in [MechanicsDSL](https://github.com/MechanicsDSL/mechanicsdsl),
and `mechanicsdsl-embed` derives its equations of motion and writes source for a
microcontroller or single-board computer. It can also tell you, before you flash
anything, what the code will cost to run and how well it will conserve energy.

## Install

```bash
pip install mechanicsdsl-embedded
```

## Generate code

Save this as `spring_mass.msl`:

```latex
\system{spring_mass}
\defvar{x}{Position}{m}
\parameter{m}{1.0}{kg}
\parameter{k}{10.0}{N/m}
\lagrangian{0.5*m*\dot{x}^2 - 0.5*k*x^2}
\initial{x=0.5, x_dot=0.0}
```

```bash
mechanicsdsl-embed generate spring_mass.msl --target c_header --precision float -o build/
mechanicsdsl-embed generate pendulum --target arduino -o build/     # a built-in preset
```

| Target | Output | Notes |
|--------|--------|-------|
| `arduino` | `.ino` sketch | Serial Plotter output |
| `raspberry_pi` | `.cpp` | NEON |
| `arm_bare` | `.cpp` | Cortex-M, no operating system |
| `c_header` | one `.h` file | Portable C99, `float` or `double`, RK4 and energy |
| `rust_no_std` | Cargo crate | `#![no_std]`, no allocator, depends only on `libm` |

`mechanicsdsl-embed targets` and `mechanicsdsl-embed presets` list the targets and the
built-in systems.

## Check before you flash

```bash
mechanicsdsl-embed inspect double_pendulum                          # equations, parameters, energy
mechanicsdsl-embed budget double_pendulum --rate 1000 --mflops 20   # operations per step, RAM
mechanicsdsl-embed verify double_pendulum --dt 0.001 --duration 10  # energy drift at your timestep
```

`budget` counts floating-point operations after common subexpressions are removed, which
is what the generated code executes. `verify` integrates with the same fixed-step RK4 as
the generated code and exits with code 4 if the energy drift exceeds `--tolerance`.

## Examples

These four are hand-finished programs that add sensors, real-time scheduling and GPIO to
the derived equations.

| Example | System | Rate | Hardware |
|---------|--------|------|----------|
| [`arduino_pendulum`](examples/arduino_pendulum/) | Pendulum with an MPU6050 IMU | 250 Hz | Arduino Uno |
| [`arduino_double_pendulum`](examples/arduino_double_pendulum/) | Double pendulum | 200 Hz | Arduino Mega 2560 |
| [`raspberrypi_pendulum`](examples/raspberrypi_pendulum/) | Pendulum | 250 Hz | Raspberry Pi 3B+ or 4 |
| [`raspberry_pi_double_pendulum`](examples/raspberry_pi_double_pendulum/) | Double pendulum | 200 Hz | Raspberry Pi 3B+ or 4 |

**Arduino.** Open the `.ino` file in the Arduino IDE, choose your board and port, upload,
and open the Serial Monitor at 115200 baud. To plot the output on a computer:

```bash
pip install pyserial matplotlib numpy
python scripts/monitor_serial.py --port /dev/ttyUSB0
```

**Raspberry Pi**, on the Pi itself:

```bash
sudo apt-get install pigpio libpigpio-dev cmake g++
mkdir build && cd build
cmake ..
make
sudo ./pendulum_rpi          # or ./double_pendulum_rpi
```

**Cross-compiling**, with Docker, for 32-bit Raspberry Pi OS:

```bash
./scripts/cross_compile_arm.sh
scp build_arm/pendulum_rpi pi@<address>:~/
```

Wiring and platform notes are in [docs/hardware_guide.md](docs/hardware_guide.md).

## What is checked

- Every `c_header` output is compiled with `gcc -std=c99 -Wall -Wextra -Werror -pedantic`,
  run for 1,000 steps and compared with a Python reference, to 1e-12 in double precision
  and 1e-4 in single.
- Rust expressions are evaluated against SymPy, and the crate is built and tested where a
  Rust toolchain is available.
- The examples' equations are compared with SciPy.
- Nothing in the automated tests runs on real hardware.

```bash
pip install -e ".[dev]"
pytest tests/ -v
```

## Requirements

Python 3.9 or later; tested on 3.10 to 3.13. Use `mechanicsdsl-core` 2.2.1 or
later: earlier versions simulate a coordinate declared as `Length` wrongly while
reporting success.

## Citing

> Parsons, N. *MechanicsDSL: A Domain-Specific Language and compiler for physical
> systems*. Zenodo. [doi:10.5281/zenodo.17771023](https://doi.org/10.5281/zenodo.17771023)

Metadata for this repository is in [CITATION.cff](CITATION.cff).

## Contributing

Reports from real hardware are especially welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT; see [LICENSE](LICENSE).

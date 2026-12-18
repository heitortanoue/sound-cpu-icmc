# SOUND - ICMC Processor

> Added the *SOUND* instruction, corresponding to opcode 52 (`110001`) on the processor.

```assembly
SOUND RX, RX, RZ
( 110001 / RX / RY / RZ / x )
```
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/77/Waveforms.svg/600px-Waveforms.svg.png" alt="wave_forms" width="230" align="right"/>

-   **RX**: wave frequency in *dHz* (*10 dHz = 1 Hz*)
-   **RY**: duration in _ms_
-   **RZ**: waveform type
    -   0: sineWave
    -   1: squareWave
    -   2: triangleWave
    -   3: sawtoothWave

## How to Run
### Using Repository Binaries
1. Clone this repository to your computer:
```bash
git clone https://github.com/totoi690/sound-cpu-icmc
```
2. Enter the `files` folder and run `montador` followed by `simulador`:
```bash
cd ./files
./montador filename.asm
./simulador filename.mif charmap.mif
```

### Building from Source
1. Clone this repository to your computer:
```bash
git clone https://github.com/totoi690/sound-cpu-icmc
```
2. Enter the `montador` folder and build the assembler:
```bash
cd ./montador
make all
```
3. Enter the `simulador` folder and build the simulator:
```bash
cd ./simulador
sh compila.sh
```

- ***Note***: Inside the `files` folder there is a test game that plays a sound as soon as the ENTER key is pressed.

## Build Requirements
- GCC and G++ compilers
- Libraries:
	- GTK2
	- SDL2

## Implementations
### Assembler (`montador`)
- Added opcode `"110001"` (*SOUND*) in `montador.c`.

### Simulator (`simulador`)
- Added the SDL2 library for sound playback:
	- Added the `-lSDL2` flag to `compila.sh`
	- Sound wave generator in `Sound.cpp`
	- Implemented sine, square, triangle, and sawtooth wave functions
- Modified the `Model` class and its `processador` method to support the new *SOUND* opcode.

## Contributors
- [Heitor Tanoue](https://github.com/totoi690)
- [Beatriz Cardoso](https://github.com/trizcard)

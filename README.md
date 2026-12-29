# Mandelbrot in Mojo

This repository contains a [Mojo](https://mojolang.org/) implementation for generating visualizations of the Mandelbrot set. 

The program compiles to a single native executable. It can render the Mandelbrot set directly to the terminal as ASCII art or produce a data file for `gnuplot` to generate a high-resolution PNG image.

### Other Language Implementations

This project is part of a suite of mandelbrot implementations in different languages.

Single Thread/Multi-thread shows the number of seconds it takes to do a 5000x5000 calculation.


| Language                                                       | Single Thread   | Multi-Thread | Simd | Multi-Thread + Simd |
| :------------------------------------------------------------- | ---------------:| -----------: | ----:| ------------------: |
| [Awk](https://github.com/jesper-olsen/mandelbrot-awk)          |           146.3 |              |      |                     |
| [C](https://github.com/jesper-olsen/mandelbrot-c)              |             3.6 |          0.6 |  0.7 |               0.2   |
| [C++](https://github.com/jesper-olsen/mandelbrot-cpp)          |             3.7 |          0.6 |  0.7 |               0.2   |
| [Erlang](https://github.com/jesper-olsen/mandelbrot_erl)       |            35.6 |          8.3 |      |                     |
| [Fortran](https://github.com/jesper-olsen/mandelbrot-f)        |             4.5 |              |      |                     |
| [Go](https://github.com/jesper-olsen/mandelbrot-go)            |             4.1 |          0.8 |  1.3 |               0.4   |
| [Goose](https://github.com/jesper-olsen/mandelbrot-goose)      |             3.9 |          0.7 |      |                     |
| [Java](https://github.com/jesper-olsen/mandelbrot-java)        |             3.9 |          0.8 |  1.4 |               0.5   |
| [Lean](https://github.com/jesper-olsen/mandelbrot-lean)        |             4.0 |          0.6 |      |                     |
| [Lua](https://github.com/jesper-olsen/mandelbrot-lua)          |            33.2 |              |      |                     |
| **[Mojo](https://github.com/jesper-olsen/mandelbrot-mojo)**    |             3.8 |          1.1 |  0.6 |               0.2   |
| [Odin](https://github.com/jesper-olsen/mandelbrot-odin)        |             4.4 |              |      |                     |
| [Py](https://github.com/jesper-olsen/mandelbrot-py)            |     (pure) 93.3 | (jax)    5.9 |      |                     |
| [R](https://github.com/jesper-olsen/mandelbrot-R)              |           335.0 |              |      |                     |
| [Rust](https://github.com/jesper-olsen/mandelbrot-rs)          |             3.9 |          0.6 |  0.7 |               0.2   |
| [Swift](https://github.com/jesper-olsen/mandelbrot-swift)      |             4.5 |          1.2 |  1.3 |               0.7   |
| [Tcl](https://github.com/jesper-olsen/mandelbrot-tcl)          |           306.9 |              |      |                     |
| [Typescript](https://github.com/jesper-olsen/mandelbrot-ts)    |             4.1 |          0.8 |      |                     |
| [Zig](https://github.com/jesper-olsen/mandelbrot-zig)          |             4.9 |          0.9 |  0.7 |               0.3   |
|                                                                |                 |              |      |                     |
| [Bash5.3](https://github.com/jesper-olsen/mandelbrot-bash)     |         10187.3 |              |      |                     |
| [Zsh](https://github.com/jesper-olsen/mandelbrot-bash)         |          2683.6 |              |      |                     |
| [Ksh (93u+m)](https://github.com/jesper-olsen/mandelbrot-bash) |          1271.5 |              |      |                     |
| [Nu](https://github.com/jesper-olsen/mandelbrot-nu)            |   (est) 17186.6 |              |      |                     |

---

## Prerequisites

You will need the following installed:

1. [Pixi](https://pixi.sh) - manages the Mojo toolchain (pinned via `pixi.toml`/`pixi.lock` in this repo, Mojo 1.0.0).
2. **Gnuplot** (required *only* for generating PNG images).

---

## Build

There are two executables: 
* mandelbrot - sequential program
* mandelbrot_accel - parallel program: SIMD, threads and GPU acceleration.

Build them with:

```sh
pixi shell
mojo build mandelbrot.mojo
mojo build mandelbrot_accel.mojo
```

---

## Usage

The compiled executable can be configured via command-line arguments using a `key=value` format.

### 1. ASCII Art Output

To render the Mandelbrot set directly in your terminal, run the executable.

```sh
./mandelbrot
```

You can change the view and resolution by passing parameters:
```sh
# Zoom in on a different area with a wider view
./mandelbrot width=120 ll_x=-0.75 ll_y=0.1 ur_x=-0.74 ur_y=0.11
```

### 2. PNG Image Generation

To create a high-resolution PNG, you first generate a data file and then process it with `gnuplot`.

**Step 1: Generate the data file**
Set `png=1` and specify the desired dimensions. Redirect the output to a file.

```sh
./mandelbrot png=1 width=1000 height=750 > image.dat
```

**Step 2: Run gnuplot**
This will read `image.dat` and create `mandelbrot.png`.

```sh
gnuplot topng.gp
```
The result is a high-quality `mandelbrot.png` image.

![PNG Image of the Mandelbrot Set](mandelbrot.png)

## Performance

Benchmarks were run on an **Apple M5** system with Mojo 1.3.0 (421b1046)

The `mandelbrot_accel` executable implements simd, multi-threading and gpu optimisations - multi-threading is using mojo's parallelize function from the
standard library. It sets up 4 threads on a M5 (which has 4 super cores + 6 efficiency cores) - this can not be increased.

The M5 GPU has 8 cores and the ALUs do Float32 (not Float64):
```
system_profiler SPDisplaysDataType | grep "Total Number of Cores"
      Total Number of Cores: 8
```

**Generating a 1000x750 data file:**
```sh
time ./mandelbrot png=1 width=1000 height=750 > image.dat
0.15s user 0.01s system 99% cpu 0.158 total
```

**Generating a 5000x5000 data file:**
```sh
time ./mandelbrot png=1 width=5000 height=5000 > image.dat
3.72s user 0.05s system 99% cpu 3.785 total

```

**Generating a 5000x5000 data file with SIMD**

```sh
time ./mandelbrot_accel png=1 width=5000 height=5000 simd=1 parallel=0 > image.dat
0.55s user 0.03s system 99% cpu 0.583 total
```

**Generating a 5000x5000 data file with Multi-Thread:**

```sh
time ./mandelbrot_accel png=1 width=5000 height=5000 simd=0 parallel=1 > image.dat
3.90s user 0.04s system 376% cpu 1.048 total
```

**Generating a 5000x5000 data file with SIMD + Multi-Thread:**

```sh
time ./mandelbrot_accel png=1 width=5000 height=5000 simd=1 parallel=1 > image.dat
0.63s user 0.03s system 295% cpu 0.224 total

```

**Generating a 20000x20000 data file with SIMD + Multi-Thread:**
```sh
time ./mandelbrot_accel png=1 width=20000 height=20000 simd=1 parallel=1 gpu=0 > image.dat
8.86s user 0.28s system 311% cpu 2.931 total

```

**Generating a 20000x20000 data file with GPU (8 cores):**
```sh
time ./mandelbrot_accel png=1 width=20000 height=20000 simd=0 parallel=0 gpu=1 > image.dat
1.10s user 0.38s system 82% cpu 1.788 total

```

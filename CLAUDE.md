# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is OpenOCD (Open On-Chip Debugger), a free and open-source on-chip debugging, in-system programming and boundary-scan testing tool for embedded target devices. This is specifically the Raspberry Pi fork with combined support for both RP2040 (Raspberry Pi Pico) and RP2350 (Raspberry Pi Pico 2) microcontrollers.

## Build System and Development Commands

This project uses GNU Autotools (autoconf/automake) for building:

### Initial Setup
```bash
# For first-time setup from git repository
./bootstrap

# Configure the build system
./configure

# Build the project
make

# Install (optional)
sudo make install
```

### Development Commands
- `make` - Build OpenOCD
- `make check` - Run self-tests  
- `make clean` - Clean build artifacts
- `make distclean` - Clean all generated files including configure output
- `make docs` - Generate documentation (requires doxygen)
- `make doxygen` - Generate API documentation
- `make pdf` - Generate PDF documentation
- `make html` - Generate HTML documentation

### Testing
- `make check` - Run any available self-tests
- `make installcheck` - Test installed binaries

## Project Architecture

### Core Components
- **src/** - Main source code directory
  - **jtag/** - JTAG interface and TAP support
  - **target/** - Target-specific debugging support (ARM, RISC-V, etc.)
  - **flash/** - Flash memory drivers (NOR/NAND)
  - **server/** - Network interfaces (GDB server, telnet, TCL)
  - **helper/** - Utility functions and common code
  - **openocd.c** - Main application entry point

### Key Directories
- **tcl/** - TCL script library for board/target configurations
  - **board/** - Board-specific configuration files
  - **target/** - Target chip configuration files  
  - **interface/** - Debug adapter configuration files
- **contrib/** - Additional tools and utilities
- **doc/** - Documentation source files
- **jimtcl/** - Embedded TCL interpreter (git submodule)

### Configuration System
OpenOCD uses layered configuration:
1. Interface configuration (debug adapter)
2. Target configuration (microcontroller/SoC)
3. Board configuration (complete development board)

#### RP2040/RP2350 Support
- **RP2040**: `target/rp2040.cfg` - Original Raspberry Pi Pico
- **RP2350**: `target/rp2350.cfg` - Raspberry Pi Pico 2 (Cortex-M33/RISC-V)
- **RP2350 RISC-V**: `target/rp2350-riscv.cfg` - RISC-V core specific
- **RP2350 Rescue**: `target/rp2350-rescue.cfg` - Recovery mode

Example usage:
```bash
# RP2040 (Pico)
openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg

# RP2350 (Pico 2) 
openocd -f interface/cmsis-dap.cfg -f target/rp2350.cfg

# RP2350 RISC-V cores
openocd -f interface/cmsis-dap.cfg -f target/rp2350-riscv.cfg
```

## Development Workflow

### Code Style
- Follow existing code conventions
- Use `tools/checkpatch.sh` to verify patch style
- Code must be endian-clean (works on both little and big endian hosts)
- Add GPL copyright headers for non-trivial changes

### Quality Assurance
- Test with Valgrind for memory issues
- Use Clang Static Analyzer for code quality
- Test with sanitizers (`-fsanitize=address -fsanitize=undefined`)
- Ensure cross-platform compatibility

### Contributing
This project uses Gerrit for code review (not GitHub pull requests):
- All patches must go through OpenOCD Gerrit server
- See HACKING file for detailed contribution guidelines
- Use `git commit -s` for signed-off commits
- Split large changes into reviewable patches

## Branch Information

- **Main development branch**: `rp2040-v0.12.0`
- **Current enhanced branch**: `feature/rp2040-rp2350-combined-support` (version 0.12.1+dev)

This is a specialized fork providing comprehensive support for both RP2040 (Raspberry Pi Pico) and RP2350 (Raspberry Pi Pico 2) microcontrollers within the broader OpenOCD ecosystem. The current enhanced version (0.12.1+dev) includes additional fixes for RISC-V alignment warnings, build system improvements, and refined driver support.

## Key Features

- **Dual Architecture Support**: RP2040 (dual Cortex-M0+) and RP2350 (dual Cortex-M33 or RISC-V)
- **Unified Flash Driver**: `rp2xxx.c` supports both chip generations
- **Enhanced SWD Support**: Multidrop SWD for complex debugging scenarios
- **Recovery Modes**: Specialized rescue configurations for both platforms
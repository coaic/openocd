# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is OpenOCD (Open On-Chip Debugger), a free and open-source on-chip debugging, in-system programming and boundary-scan testing tool for embedded target devices. This is specifically the Raspberry Pi fork focused on RP2040 support and Raspberry Pi Pico integration.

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

Example usage:
```bash
# Using board configuration
openocd -f board/pico.cfg

# Using separate interface and target configs
openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg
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
- **Current working branch**: `bug/rp2040/20250809_unused_variable-a`

This is a specialized fork focusing on RP2040 (Raspberry Pi Pico) support within the broader OpenOCD ecosystem.
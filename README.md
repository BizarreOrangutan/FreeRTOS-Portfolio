# FreeRTOS-Portfolio

A FreeRTOS-based embedded project for the Raspberry Pi Pico (RP2040) microcontroller. This project demonstrates real-time operating system concepts and embedded programming techniques.

## Prerequisites

### Required Software

1. **Visual Studio 2022 with C++ Build Tools**
   - Download Visual Studio 2022 Community (free)
   - During installation, select "C++ build tools" workload
   - This includes CMake and Ninja build system

2. **ARM GNU Toolchain** (arm-none-eabi)
   - Download from [ARM Developer](https://developer.arm.com/downloads/-/gnu-rm)
   - **Important**: This is required for cross-compiling to the RP2040 microcontroller
   - Recommended version: 10.3-2021.10 or newer

3. **Git** (for cloning submodules)

### Build System
This project uses **Ninja** as the build system for faster compilation. Ninja is included with Visual Studio 2022 C++ build tools.

### ARM Toolchain Installation

#### Windows
1. Download the Windows installer from ARM Developer
2. Install to the default location (typically `C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\<version>`)
3. **Set environment variable** (required for this project):
   ```cmd
   set ARM_TOOLCHAIN_PATH=C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\14.3 rel1
   ```
   Or add it permanently through System Properties > Environment Variables

4. **Open Visual Studio 2022 Developer Command Prompt** or **Developer PowerShell**
   - This ensures all build tools (CMake, Ninja) are available in the PATH

#### Linux
```bash
sudo apt update
sudo apt install gcc-arm-none-eabi
export ARM_TOOLCHAIN_PATH=/usr
```

#### macOS
```bash
brew install --cask gcc-arm-embedded
export ARM_TOOLCHAIN_PATH=/usr/local
```

### Pico SDK Setup

This project uses the Pico SDK as a submodule and automatically handles most setup. However, you need:

1. **PICO_SDK_PATH environment variable** (optional but recommended):
   ```cmd
   # Windows
   set PICO_SDK_PATH=%cd%\build\pico-sdk
   
   # Linux/macOS
   export PICO_SDK_PATH=$(pwd)/build/pico-sdk
   ```

## Project Setup

### 1. Clone the Repository
```bash
git clone https://github.com/BizarreOrangutan/FreeRTOS-Portfolio.git
cd FreeRTOS-Portfolio
```

### 2. Initialize Submodules
```bash
git submodule update --init --recursive
```

### 3. Open Visual Studio 2022 Developer Command Prompt
- Search for "Developer Command Prompt for VS 2022" in Start Menu
- Navigate to your project directory:
```cmd
cd "C:\path\to\FreeRTOS-Portfolio"
```

### 4. Create Build Directory and Configure
```cmd
mkdir build
cd build
cmake -G "Ninja" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..
```

### 5. Build the Project
```cmd
ninja -j[number_of_processors]
```
Replace `[number_of_processors]` with your CPU core count (e.g., `ninja -j8` for 8 cores)

**Alternative build commands:**
```cmd
# Build with all available cores
ninja

# Build specific target
ninja blink
```

## Environment Variables Summary

For this project to work correctly, you need these environment variables:

| Variable | Purpose | Example Value |
|----------|---------|---------------|
| `ARM_TOOLCHAIN_PATH` | ARM GCC toolchain location | `C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\14.3 rel1` |
| `PICO_SDK_PATH` | Pico SDK location (optional) | `%cd%\build\pico-sdk` |

## VS Code Setup

If using VS Code, the project includes IntelliSense configuration that depends on the `ARM_TOOLCHAIN_PATH` environment variable. Make sure it's set before opening VS Code.

## Flashing to Pico

1. Hold the BOOTSEL button while connecting the Pico to USB
2. Copy the generated `.uf2` file from the `build` directory to the Pico's mass storage device
3. The Pico will automatically reboot and run your program

## Project Structure

```
├── src/                    # Main application source code
├── lib/                    # Libraries and dependencies
│   └── FreeRTOS-Kernel/   # FreeRTOS kernel (submodule)
├── build/                  # Build output directory
├── .vscode/               # VS Code configuration
└── CMakeLists.txt         # Main CMake configuration
```

## Troubleshooting

### Common Issues

1. **"arm-none-eabi-gcc not found"**
   - Ensure ARM toolchain is installed
   - Verify `ARM_TOOLCHAIN_PATH` environment variable is set correctly
   - Restart your terminal/IDE after setting environment variables

2. **CMake configuration fails**
   - Check that all submodules are initialized: `git submodule update --init --recursive`
   - Ensure CMake version is 3.13 or higher

3. **Build fails**
   - Make sure you're building from the `build` directory
   - Try cleaning and rebuilding: `rm -rf build && mkdir build && cd build && cmake .. && cmake --build .`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
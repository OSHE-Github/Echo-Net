# 💻 Software Installation (Windows)

This guide walks through setting up a Windows development environment, downloading the EchoNet firmware, and flashing it onto the ESP32-S3.

## 1. Install the prerequisites

1. Install [Git](https://git-scm.com/install/windows).
2. Install [Visual Studio Code](https://code.visualstudio.com/download) or your IDE of choice.
   - This step is optional if you don't plan to modify the firmware.

## 2. Install Rust

Rustup is the official toolchain installer and version manager for Rust. It includes three components:

- **rustc:** The Rust compiler.
- **Cargo:** The build system and package manager.
- **rustup:** The Rust version and toolchain manager.

Install Rustup from [rustup.rs](https://rustup.rs/) or run the following command in PowerShell:

```powershell
winget install --id Rustlang.Rustup -e
```

Choose to proceed with the default standard installation. Close PowerShell after installation if you installed Rustup through the terminal.

## 3. Verify the installation

Open a new PowerShell window and run:

```powershell
rustup --version
rustc --version
cargo --version
```

Each command should display its respective version number.

If you receive an error instead, the installation may have failed or the environment variables may not have loaded properly. Try restarting PowerShell or your computer.

## 4. Install the Espressif toolchain and required tools

The ESP32-S3 uses the Xtensa architecture, which requires a specialized Rust compiler provided by Espressif. We use `espup` to install and manage this toolchain.

Install `espup` using Cargo:

```powershell
cargo install espup --locked
```

Verify the installation:

```powershell
espup --version
```

Install the Espressif toolchain:

```powershell
espup install
```

Next, install `espflash`, which is used to flash firmware onto the ESP32-S3 and monitor its serial output:

```powershell
cargo install espflash --locked
```

Verify the installation:

```powershell
espflash --version
```

## 5. Download the repository

Create a folder where you want to store the project and open PowerShell in that folder.

Clone the EchoNet repository:

```powershell
git clone https://github.com/OSHE-Github/Echo-Net.git
```

Navigate to the software directory:

```powershell
cd .\Echo-Net\Software
```

## 6. Flash the firmware

Connect your ESP32-S3 development board to your computer using a USB-C cable.

From the `Echo-Net\Software` directory, run:

```powershell
cargo run
```

The first build may take several minutes while Cargo downloads and compiles all required dependencies. Subsequent builds should generally be faster.

Once compilation is complete, `espflash` will flash the firmware onto the connected device and open the serial monitor.

---

**Troubleshooting:** If Windows does not recognize your development board, you may need to install the appropriate USB-to-serial driver for your board.

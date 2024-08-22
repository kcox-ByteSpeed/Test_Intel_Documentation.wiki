# Pulling Logs Using SELViewer Utility on Windows
> This guide is intended for use with legacy systems where the Intel® System Event Log (SEL) Viewer Utility is required. For modern systems running Windows Server 2019 and Windows Server 2022, it is recommended to use Intel's SysInfo tool instead for enhanced compatibility and functionality.

## Prerequisites
- **Administrative Rights:** You need administrative permissions to install and run the utility on Windows.

## Installation Instructions
1. Download the latest Java Runtime Environment (JRE)
    > **Note:** Do not install Java Development Kit (JDK)
2. Install JRE
    - Download and install the JRE X64 version compatible with your Windows OS.
        > If using Windows PE, install the JRE on a USB pen drive. Ensure it is the same version as your OS.
        > 1. While installing JRE on USB pen drive to support Windows PE OS, change the installation directory USB pen drive (for example, D:\)
        > 2. Set the JRE path:
        >       ```bash 
        >       PATH=%PATH%;\<USB-DIRECTORY\>:\bin
        >       ```
        >       - Replace <USB-DIRECTORY> with the path to the JRE installation directory. 

2. Prepare the SEL Viewer Utility
    - Copy all files and subdirectories from the SEL Viewer release location to a folder on your hard drive (e.g., `C:\Selview`).

3. Install the Utility
    - Open a command prompt with administrative privileges.
    - Navigate to the installation directory:
        - For 32-bit Windows:
            ```bash
            cd C:\Selview\Windows\x86\imbdriver
            ```

        - For 64-bit Windows/Windows PE:
            ```bash
            cd C:\Selview\Windows\x64\imbdriver
            ```

    - Execute the installation script:
        ```bash
        install.cmd
        ```

        > The script installs the IPMI driver. If an existing IPMI driver from Microsoft is present, it will not be replaced.

4. Run the SEL Viewer Utility
    - Open a command prompt.
    - Navigate to the directory where selview.exe is located:
        ```bash
        cd C:\Selview\Windows\x64
        ```

    - Execute the SEL Viewer Utility:
        ```bash
        selview.exe
        ```

        > If selview.exe does not run a reboot may be required to finish installing dependencies.

## Important Notes
- Ensure you have the correct version of JRE installed for your OS.
- If you encounter issues with the IPMI driver, verify that no conflicting drivers are installed.
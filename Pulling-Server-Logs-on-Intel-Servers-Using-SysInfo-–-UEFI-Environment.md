# Pulling Server Logs on Intel Servers Using SysInfo – UEFI Environment
## Overview
> The Intel® Server Information Retrieval Utility (SysInfo) is a tool designed to collect system information from Intel® Server Boards and Intel® Server Systems. It is compatible with the UEFI environment and supports a wide range of Intel® server products. The information collected is recorded in various log files, useful for diagnostics, troubleshooting, and system management.

> Watch the instructional video for steps on [using SysInfo in a UEFI environment.][sysinfo_video]

Prerequisites
- Supported Intel® Server Products: Confirm that your server is supported (e.g., Intel® Server Board S2600WT Family).
- UEFI Shell Access: Ensure the server can boot into the UEFI shell.
- Administrative Permissions: Ensure you have the necessary permissions to perform these actions.

## Installation Instructions
1. [Download the SysInfo Utility:][sysinfo_download]
2. Prepare the Environment:
    - Boot the server into the UEFI shell by pressing <kbd>F6</kbd> for the boot manager.
    - Create a directory (e.g., fs0:\sysinfo).
    - Copy the downloaded .zip file to the directory and unzip it.

3. Run the Utility:
- Navigate to the UEFI folder within the unzipped directory.
- Execute the command sysinfo.efi to start the utility.
- The collected data is saved in three log files (sysinfo_log.txt, RAID_NVRAMlog.txt, PCI_Log.txt) in the LogFiles directory.

## Command Usage
- Basic Command: sysinfo.efi
- Non-Interactive Mode: sysinfo.efi -ni
- Include RAID Information: sysinfo.efi -raid

## Removal Instructions
1. Boot the server into the UEFI shell.
2. Navigate to the directory where SysInfo was installed.
3. Delete all files and directories related to SysInfo.

## Log File Descriptions
- BMC SEL (System Event Log): Captures critical hardware events and error codes from the BMC.
- BIOS_Settings.txt: A snapshot of the current BIOS settings.
- Memory_Dump.log: Details memory usage, errors, and configuration.

## Important Notes
- Backplane Drives: SysInfo may not retrieve hard drive information if the drives are installed onto a backplane. Ensure drives are connected directly to the system board for accurate log collection.

## Sources
- [Intel® Server BIOS Support Central][support_central]
- [Sysinfo Video – Intel System Information Retrieval Utility][sysinfo_video]
- [User Guide for Intel System Information Retrieval Utility (Sysinfo)][sysinfo_home]
- [Server Information Retrieval Utility (SysInfo) for Intel® Server Boards and Intel® Server Systems Download][sysinfo_download]


[support_central]:https://www.intel.com/content/www/us/en/support/articles/000088822/server-products.html
[sysinfo_video]: https://www.intel.com/content/www/us/en/support/articles/000032842/server-products.html
[sysinfo_home]: https://www.intel.com/content/www/us/en/support/articles/000023940/server-products/server-boards.html
[sysinfo_download]: https://www.intel.com/content/www/us/en/download/765096/server-information-retrieval-utility-sysinfo-for-intel-server-boards-and-intel-server-systems.html?wapkw=%20Intel%20System%20Information%20Retrieval%20Utility%20(Sysinfo)

## Revision History
| Revision | Date       | Comments                                                                 | Author     |
|----------|------------|--------------------------------------------------------------------------|------------|
| 1.0      | 08/19/2024 | Initial release | Keegan Cox |
| 1.1      | 08/21/2024 | Revisions | Keegan Cox |

# Keylogger Defense System

A Python-based defense tool that monitors and blocks pynput-based keyloggers in real-time. This system continuously scans for suspicious processes, detects keylog file activity, and automatically terminates threats to protect your system from unauthorized keystroke logging.

## Features

- **Real-time Process Monitoring**: Continuously scans for Python processes using the pynput library
- **VS Code Integration Detection**: Specifically monitors VS Code child processes that might be running keyloggers
- **File Activity Monitoring**: Detects and secures keylog files (default: `keylog.txt`)
- **Automatic Threat Response**: Terminates suspicious processes and removes or clears keylog files
- **Cross-Platform Support**: Works on Windows, macOS, and Linux
- **Detailed Logging**: Provides real-time alerts and status updates

## Requirements

- Python 3.6 or higher
- `psutil` library (install via pip)

## Installation

1. Clone or download the repository
2. Install the required dependency:
   ```bash
   pip install psutil
   ```
3. Run the script:
   ```bash
   python keylogger_defense.py
   ```

## Usage

1. Execute the script with Python:
   ```bash
   python keylogger_defense.py
   ```

2. The system will start monitoring immediately and display status messages.

3. The tool will:
   - Scan for suspicious processes every 2 seconds
   - Display alerts when threats are detected
   - Automatically block and terminate keylogger processes
   - Secure any detected keylog files

4. Press `Ctrl+C` to stop monitoring and exit the program safely.

## How It Works

The Keylogger Defense System operates through several key mechanisms:

1. **Process Detection**: Uses `psutil` to iterate through all running processes, identifying Python executables that import or use the `pynput` library.

2. **VS Code Monitoring**: Specifically checks VS Code processes and their child Python processes for keylogger-related keywords.

3. **File Monitoring**: Checks for the presence of `keylog.txt` and monitors its modification times and sizes.

4. **Threat Response**: When a threat is detected, the system:
   - Terminates the suspicious process
   - Removes or clears the keylog file contents
   - Logs all actions taken

## Disclaimer

⚠️ **WARNING**: This tool terminates processes and modifies files. Use with caution as it may affect legitimate applications or data. The authors are not responsible for any unintended consequences, data loss, or system instability caused by the use of this tool.

- Always backup important data before running
- Test in a controlled environment first
- Be aware that false positives may occur
- This tool is for educational and defensive purposes only

## License

This project is licensed under the MIT License - see the LICENSE file for details (if applicable).

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Support

If you encounter any issues or have questions, please open an issue in the repository.

# Installation Guide

This guide covers various ways to install PyPositron and common installation scenarios.

## Basic Installation

### Using pip (Recommended)

```bash
pip install py-positron
```

### Using pip with Virtual Environment

```bash
python -m venv pypositron-env
source pypositron-env/bin/activate  # On Windows: pypositron-env\Scripts\activate
pip install py-positron
```

## System Requirements

- Python 3.7 or higher
- Operating System: Windows, Linux, or macOS
- Internet connection (for downloading dependencies)

## Dependencies

PyPositron automatically installs the following dependencies:
- `pywebview` - For creating desktop applications with web technologies
- `pathlib2` - For enhanced path handling

## Platform-Specific Notes

### Windows
- No additional requirements for basic functionality
- For advanced features, you may need Visual C++ Redistributable

### Linux
- May require additional packages depending on your distribution:
  ```bash
  # Ubuntu/Debian
  sudo apt-get install python3-tk python3-dev
  
  # Fedora/RHEL
  sudo dnf install python3-tkinter python3-devel
  ```

### macOS
- Python 3 from python.org is recommended over system Python
- Xcode Command Line Tools may be required:
  ```bash
  xcode-select --install
  ```

## Verification

To verify your installation, run:

```bash
positron
```

This should display the help text of PyPositron.

## Troubleshooting Installation

### Common Issues

**Issue**: `positron` command not found
**Solution**: Ensure Python's Scripts directory is in your PATH, or use:
```bash
python -m py_positron --version
```

**Issue**: Permission denied errors
**Solution**: Use `--user` flag or virtual environment:
```bash
pip install --user py-positron
```

**Issue**: SSL certificate errors
**Solution**: Upgrade pip and certificates:
```bash
pip install --upgrade pip certifi
pip install py-positron
```

For more installation troubleshooting, see [Troubleshooting](Troubleshooting.md).

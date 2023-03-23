# Pylog developer documentation

Pylog is a simple keylogger written in Python that captures and logs every keystroke typed on the keyboard. This documentation will provide a detailed explanation of the Pylog architecture and implementation.

# Architecture

Pylog consists of two main components:
- `core`: This directory contains the keylogger implementation.
- `pyproject.toml`: This file contains the project configuration information, including dependencies.

The keylogger implementation consists of one main module:
- `keylogger.py`: The main file.

# Implementation

The `keylogger.py` file is responsible for capturing and logging keystrokes. It uses the pynput library to monitor keyboard events and log them to a file. The following are the functions contained in the file. To know more about a function, check the docstring.

- `on_press(key)`: This method is called when a key is pressed. It logs the key to the logging file.
- `on_release(key)`: This method is called when a key is released. It checks if the key is the escape key and stops the keylogger if it is.
- `write_file(keys): A helper function to save the keystrokes to a text file.

# Dependencies

- `pynput`: A library for monitoring and controlling input devices such as keyboards and mice.
- `poetry`: A dependency management and packaging tool for Python.

# License

This project is licensed under the MIT License—see the [LICENSE.md](https://github.com/mihirvagal/pylog/blob/main/LICENSE.md) file for details.
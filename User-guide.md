# Foreword

Pylog is a simple keylogger written in Python that captures and logs every keystroke typed on the keyboard. The program runs in the background and saves the logged data in a text file. It can be used for educational purposes or as a tool for monitoring computer usage. This guide will provide a detailed explanation of how to install and use Pylog.

# Getting started

Firstly, clone the repository to your system by running the following command in your terminal or command prompt:
```bash
git clone https://github.com/mihirvagal/pylog.git
```
Then, install the requirements using Poetry by running the following command in your terminal or command prompt:
```bash
poetry install
```

# Usage

To run Pylog, navigate to the Pylog directory and run the following command in your terminal or command prompt:
```bash
poetry run python core/keylogger.py
```
Once Pylog is running, it will capture and log every keystroke typed on the keyboard, including special keys such as function keys and arrow keys. To stop the keylogger, press the <kbd>Esc</kbd> key. The logged data will be saved in a text file named `log_[UNIX TIME].txt` in the Pylog directory.

# Disclaimer

This keylogger is intended for educational or monitoring purposes only. Do not use it for malicious purposes. The author is not responsible for any misuse of this program.


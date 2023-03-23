# Foreword

Pylog is a simple keylogger written in Python that captures and logs every keystroke typed on the keyboard. The program runs in the background and saves the logged data in a text file. It can be used for educational purposes or as a tool for monitoring computer usage. This guide will provide a detailed explanation of how to install and use Pylog.

# Getting started

Firstly, create a fresh directory on your computer wherein you are planning to install Pylog. After that, make sure [Git](https://git-scm.com/) is installed on your system. You can either manually install it by clicking on the hyperlink, or open your terminal <sup name="source">[[1]](#expanded)</sup> and run the following command:

For macOS or Linux distros (also applies to WSL):
```sh
$ brew install git             # macOS
$ sudo apt-get install git     # Ubuntu
$ sudo yum install git         # Fedora
$ sudo pacman -S git           # Arch
```
For Windows
```powershell
>> winget install --id Git.Git -e --source winget  # only for Windows 10 or above
```

After that, install [Poetry](https://python-poetry.org/) on your system.
```sh
$ curl -sSL https://install.python-poetry.org | python3 -
$ export PATH=$PATH:~/.local/share/pypoetry/venv/bin/poetry                 # for Linux/WSL
$ export PATH=$PATH:~/Library/Application Support/pypoetry/venv/bin/poetry  # for macOS
```
```powershell
>> (Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
>> $env:Path += "~\%APPDATA%\pypoetry\venv\Scripts\poetry\"
```

After doing that, clone the repository to the designated directory on your system by running the following command:
```sh
$ mkdir pylog && cd pylog                             # for macOS/Linux/WSL
$ git clone https://github.com/mihirvagal/pylog.git   # for macOS/Linux/WSL
```
```powershell
>> New-Item -ItemType Directory pylog  # for Windows
>> Set-Location .\pylog\               # for Windows
```
Then, install the requirements using Poetry by running the following command in your terminal or command prompt:
```sh
$ poetry install
```

# Usage

To run Pylog, navigate to the Pylog directory and run the following command in your terminal or command prompt:
```sh
$ poetry run python core/keylogger.py
```
Once Pylog is running, it will capture and log every keystroke typed on the keyboard, including special keys such as function keys and arrow keys. To stop the keylogger, press the <kbd>Esc</kbd> key. The logged data will be saved in a text file named `log_[UNIX TIME].txt` in the Pylog directory.

# Disclaimer

This keylogger is intended for educational or monitoring purposes only. Do not use it for malicious purposes. The author is not responsible for any misuse of this program.

***
<a name="expanded">[1](#source)</a>: Here, "terminal" means either the terminal on macOS or GNU/Linux, or the command prompt or Powershell on Windows.
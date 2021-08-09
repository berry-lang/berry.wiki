# Basic Information

## Introduction

Berry is an ultra-lightweight dynamic type embedded scripting language.
The language mainly supports procedural programming, as well as
object-oriented programming and functional programming. An important
design goal of Berry is to be able to run on embedded devices with very
small memory, so the language is very streamlined. Nevertheless, Berry
is still a feature-rich scripting language.

## Start using

### Get Interpreter

Readers can go to the project's GitHub page
<https://github.com/skiars/berry> to get the source code of the Berry
interpreter. Readers need to compile the Berry interpreter by
themselves. The specific compilation method can be found in the
README.md document in the root directory of the source code, which can
also be viewed on the GitHub page of the project.

First, you must install software such as GCC, git, and make. If you do
not use version control, you can download the source code directly on
GitHub without installing git. Readers can use search engines to
retrieve information about these software. Readers using Linux and macOS
systems should also install the GNU Readline library[^1]. Use `git`
command [^2] Clone the interpreter source code from the remote warehouse
to the local:

``` bash
git clone https://github.com/skiars/berry.git
```

Enter the berry directory and use the `make` command to compile the
interpreter:

``` bash
cd berry
make
```

Now you should be able to find the executable file of the interpreter in
the *berry* directory (in Windows systems, the file name of the
interpreter program is "*berry.exe*", while in Linux and macOS systems
the file name is "*berry*"), you can run the executable file directly
[^3] To start the interpreter. In Linux or macOS, you can use the
command

[^1]: For GNU Readline, the installation command for the Debian series
    of Linux distributions is `sudo apt install libreadline-dev`, and
    the installation command for the RedHat series of Linux
    distributions is `yum install readline-devel `, under macOS The
    installation command is `brew install readline`. In addition, it is
    easy to find GNU Readline documentation and related materials in
    search engines.

[^2]: commands need to be used in the \"command line interface\" after
    the preparation work is completed. The command line environment in
    Windows systems is usually a command prompt (CMD) window, while the
    command line environment in Unix-like systems is usually Called
    \"Terminal\" (Terminal). This is not very accurate, but it will not
    be expanded here.

[^3]: In Windows, you can directly double-click to run the executable
    file. In Linux or macOS, use the terminal to run it. You can also
    run the interpreter in the Windows command prompt window. Please
    refer to the README.md file for specific usage.
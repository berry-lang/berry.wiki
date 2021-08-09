# Chapter 1 - Basic Information

## 1.1 Introduction

Berry is an ultra-lightweight dynamic type embedded scripting language. The language mainly supports procedural programming, as well as object-oriented programming and functional program- ming. An important design goal of Berry is to be able to run on embedded devices with very small memory, so the language is very streamlined. Nevertheless, Berry is still a feature-rich scripting language.

## 1.2 Start using

### 1.2.1 Get Interpreter

Readers can go to the project’s GitHub page https://github.com/skiars/berry to get the source code of the Berry interpreter. Readers need to compile the Berry interpreter by themselves. The specific compilation method can be found in the README.md document in the root directory of the source code, which can also be viewed on the GitHub page of the project.

First, you must install software such as GCC, git, and make. If you do not use version control, you can download the source code directly on GitHub without installing git. Readers can use search engines to retrieve information about these software. Readers using Linux and macOS systems should also install the GNU Readline library1. Use git command 2 Clone the interpreter source code from the remote warehouse to the local:

```
git clone https://github.com/skiars/berry.git
```

Enter the berry directory and use the make command to compile the interpreter:

```
cd berry
make
```

Now you should be able to find the executable file of the interpreter in the berry directory (in Windows systems, the file name of the interpreter program is “berry.exe”, while in Linux and macOS systems the file name is “berry”), you can run the executable file directly 3 To start the interpreter.


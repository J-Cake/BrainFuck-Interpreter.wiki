# Installation

BrainFuck Interpreter does not have installers - Yet. I plan on releasing the entire project as a platform, but I have to move at my own pace. Instead, you will have to build the interpreter from source. Don't worry, it's not a difficult job.

## Prerequisites

If you've looked at the Repo's Code page, you'll note that the project is a TypeScript one. This means you will need Node.JS, NPM and the TypeScript Compiler. Installing NodeJS and NPM is system dependent, but on Windows and MacOS, simply install NodeJS and NPM comes bundled. On Linux, Node must be installed through the command line.

```
$ sudo apt-get install nodejs npm
```
Then install TypeScript by running the following in a terminal

```
$ npm install -g typescript
```

## Cloning the Repo:

Fetching the source requires nothing more than a simple git clone:

```
$ git clone https://github.com/J-Cake/BrainFuck-Interpreter.git
```
## Install Dependencies

Install dependencies:

```
$ sudo npm install
```

## Compile

Compile the program

```
$ tsc
```

## Link the project

This allows it to be used like a regular command line program.

```
$ sudo npm link ./dist/cli-entry.js
```

The file `./dist/cli-entry.js` is the entry point for the command line program. It is located inside the `dist` directory as that is the compiler output for the typescript compiler.

## Final step 

Confirm the installation was successful by running the REPL.

```
$ bfc
```

If you don't see an error message and instead a REPL interface, success, you have installed BrainFuck.
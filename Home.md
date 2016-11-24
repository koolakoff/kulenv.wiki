## Overview
**kulenv** - is a set of Linux environment configurations intended for simplify development process. kulenv includes config of bash console environment and vim editor oriented for Git-based development process  

## Commands
kulenv introduces number of alias and bash commands:

### fw

Find Word - it is recursive grep that looks for regexp

Syntax:

    fw <regexpp>

Example:

    fw Hello
    fw "\<mach-this-word\>"

### fws

Same as `fw`, but search only into C source and header files


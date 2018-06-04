Solidity is a programming language that looks similar to JavaScript  and is used to write smart contracts on Ethereum. Solidity code needs to be compiled in bytecode in order to be understood by the Ethereum Virtual Machine (EVM). The language is strongly typed with the possibility to define custom data structures. 

### File Ending

Files that contain solidity code need to end in ".sol". 

### Pragma

Every solidity file starts with a line like

```javascript
pragma solidity ^0.4.0;
```

This statement is meant for the compiler. This pragma ensures that the source code is only meant for compiler versions that are not older than 0.4.0 and not newer than 0.5.0. This ensures that the contract always compiles the way we intended it because compilers within this range are backward compatible.

### Imports

You may import other ".sol" files from the same directory by calling

```javascript
import "./MyContract.sol";
```

or

```javascript
import "./MyContract.sol" as SomeContract;
```

### Comments

Single-line comments (//) and multi-line comments (/\*...\*/) are possible.

```javascript
// This is a single-line comment.

/*
This is a
multi-line comment.
*/
```

# Opcodes:

Byte | Code   | Arguments          | English                  | Description
---- | ------ | ------------------ | ------------------------ | --------------------------------------------
0x0# |        |                    | **Push Numeric**         |
0x00 | `PU08` | value              | Push u8                  | Push u8
0x01 | `PU16` | value              | Push u16                 | Push u16
0x02 | `PU32` | value              | Push u32                 | Push u32
0x03 | `PU64` | value              | Push u64                 | Push u64
0x04 | `PI08` | value              | Push i8                  | Push i8
0x05 | `PI16` | value              | Push i16                 | Push i16
0x06 | `PI32` | value              | Push i32                 | Push i32
0x07 | `PI64` | value              | Push i64                 | Push i64
0x08 | `PF32` | value              | Push f32                 | Push f32
0x09 | `PF64` | value              | Push f64                 | Push f64
0x1# |        |                    | **Push Misc**            |
0x10 | `PTRU` | value              | Push true                | Push true
0x11 | `PFLS` | value              | Push false               | Push false
0x12 | `PSTR` | value              | Push str                 | Push str
0x13 | `PFUN` | value              | Push function            | Push function
0x14 | `PLBL` | value              | Push Label               | Push label
0x2# |        |                    | **Stack Operations**     |
0x20 | `CAST` | type               | Cast                     | Pop the top and cast it to `type`
0x21 | `DELE` |                    | Delete                   | Delete the top off the stack
0x22 | `SWAP` |                    | Swap                     | Swap the top two elements on the stack
0x23 | `DUPE` |                    | Duplicate                | Duplicate the item on top of the stack
0x3# |        |                    | **Comparison**           |
0x30 | `CMPE` |                    | Compare Equal            | Push `pop() == pop()`
0x31 | `CMPG` |                    | Compare Greater Than     | Push `pop() > pop()`
0x32 | `CPGE` |                    | Compare Greater or Equal | Push `pop() >= pop()`
0x33 | `CMPL` |                    | Compare Less Than        | Push `pop() < pop()`
0x34 | `CPLE` |                    | Compare Less or Equal    | Push `pop() <= pop()`
0x35 | `CPNE` |                    | Compare Not Equal        | Push `pop() != pop()`
0x4# |        |                    | **Functions**            |
0x40 | `FUNC` | name               | Function                 | Define a function
0x41 | `RETN` |                    | Return                   | Return
0x42 | `CALL` | name               | Call                     | Call a function (label)
0x43 | `CALS` | return, types      | Call Stack               | Pop a function off the stack and call it
0x5# |        |                    | **Jump**                 |
0x50 | `LABL` | name               | Label                    | Define a label
0x51 | `JUMP` | name               | Jump                     | Jump to a label
0x52 | `JEQZ` | name               | Jump Equal Zero          | Jump to a label if `pop() == 0`
0x53 | `JNEZ` | name               | Jump Not Equal Zero      | Jump to a label if `pop() != 0`
0x54 | `JGTZ` | name               | Jump Greater Than Zero   | Jump to a label if `pop() > 0`
0x55 | `JGEZ` | name               | Jump Greater Equal Zero  | Jump to a label if `pop() >= 0`
0x56 | `JLTZ` | name               | Jump Less Than Zero      | Jump to a label if `pop() < 0`
0x57 | `JLEZ` | name               | Jump Less Equal Zero     | Jump to a label if `pop() <= 0`
0x6# |        |                    | **Memory Operations**    |
0x60 | `LLOC` | name               | Load Local               | Push local named `name`
0x61 | `SLOC` | name               | Store Local              | Pop and store local named `name`
0x62 | `ADRL` | name               | Address Local            | Push address of local named `name`
0x63 | `LARG` | name               | Load Argument            | Push argument named `name`
0x64 | `SARG` | name               | Store Argument           | Pop and store argument named `name`
0x65 | `ADRA` | name               | Address Argument         | Push address of argument named `name`
0x66 | `LGLO` | name               | Load Global              | Push global named `name`
0x67 | `SGLO` | name               | Store Global             | Pop and store global named `name`
0x68 | `ADRG` | name               | Address Global           | Push address of global named `name`
0x69 | `READ` |                    | Read                     | Pop a pointer, push the value at it
0x6A | `WRIT` |                    | Write                    | Pop a pointer `p`, pop `a`, write `a` to `p`
0x7# |        |                    | **Integer Arithmetic**   |
0x70 | `IADD` |                    | Integer Add              | Push `pop() + pop()`
0x71 | `ISUB` |                    | Integer Subtract         | Push `pop() - pop()`
0x72 | `IMUL` |                    | Integer Multiply         | Push `pop() * pop()`
0x73 | `IDIV` |                    | Integer Divide           | Push `pop() / pop()`
0x74 | `IMOD` |                    | Integer Remainder        | Push `pop() % pop()`
0x75 | `INEG` |                    | Integer Negate           | Push `-pop()`
0x8# |        |                    | **Float Arithmetic**     |
0x80 | `FADD` |                    | Float Add                | Push `pop() + pop()`
0x81 | `FSUB` |                    | Float Subtract           | Push `pop() - pop()`
0x82 | `FMUL` |                    | Float Multiply           | Push `pop() * pop()`
0x83 | `FDIV` |                    | Float Divide             | Push `pop() / pop()`
0x84 | `FMOD` |                    | Float Remainder          | Push `pop() % pop()`
0x85 | `FNEG` |                    | Float Negate             | Push `-pop()`
0x9? |        |                    | **Bitwise**              |
0x90 | `BSHL` |                    | Bitwise Left Shift       | Push `pop() << pop()`
0x91 | `BSHR` |                    | Bitwise Right Shift      | Push `pop() >> pop()`
0x92 | `BAND` |                    | Bitwise And              | Push `pop() & pop()`
0x93 | `BWOR` |                    | Bitwise Or               | Push `pop() or pop()`
0x94 | `BXOR` |                    | Bitwise Xor              | Push `pop() ^ pop()`
...  | ...    | ...                | ...                      | ...
0xE# |        |                    | **Meta**                 |
0xE0 | `EXFN` | name, return, args | External Function        | Define an external function
0xE1 | `INFN` | name, return       | Internal Function        | Define an internal function
0xE2 | `FPRM` | func, name, type   | Function Parameter       | Define an parameter for a function
0xE3 | `FLOC` | func, name, type   | Function Local           | Define a local for a function
0xE4 | `GLOB` | name, type         | Global                   | Define a global variable
0xE5 | `DATA` | name, bytes        | Data                     | Arbitrary data (not accessible at runtime)
0xF? |        |                    | **Reserved**             |
0xFF | `NOOP` |                    | No Operation             | Nothing6

# Opcode Parameters

Name     | Type   | Description
-------- | ------ | -----------
`name`   | string | u32, u8[]
`return` | type   | u8
`args`   | type[] | u8[]
`bytes`  | byte[] | u32, u8[]

# Types

Bits   | Hex | Type   | Description
------ | --- | ------ | -----------------------------------
0b0000 | 0x0 | `u8`   | 1 byte unsigned int
0b0001 | 0x1 | `u16`  | 2 byte unsigned int
0b0010 | 0x2 | `u32`  | 4 byte unsigned int
0b0011 | 0x3 | `u64`  | 8 byte unsigned int
0b0100 | 0x4 | `i8`   | 1 byte signed int
0b0101 | 0x5 | `i16`  | 2 byte signed int
0b0110 | 0x6 | `i32`  | 4 byte signed int
0b0111 | 0x7 | `i64`  | 8 byte signed int
0b1000 | 0x8 | `f32`  | 4 byte float
0b1001 | 0x9 | `f64`  | 8 byte float
0b1010 | 0xA | `str`  | pointer to length: u32, chars: u8[]
0b1011 | 0xB | `ptr`  | pointer: system dependent size
0b1100 | 0xC | **?**  | **reserved**
0b1101 | 0xD | **?**  | **reserved**
0b1110 | 0xE | **?**  | **reserved**
0b1111 | 0xF | `void` | 0 bytes

# Text Format

Opcodes in the text format start with the opcode name, followed by space separated arguments.

Arrays are surrounded by `[]`, each element is space separated.

Strings should be surrounded by quotes, identifiers should not. Identifiers are things like function names, local names, parameter names, types, etc.

## Example:

```
EXFN printf i32 [str i32]
PI32 8
PI32 4
IADD

PSTR "8 + 4 = %d\n"
CALL printf
```

# Binary format

Opcodes in the binary format start with the opcode byte, followed by the arguments.

All arrays are prefixed with a u32 length followed by the elements.

## Example:

_// TODO_

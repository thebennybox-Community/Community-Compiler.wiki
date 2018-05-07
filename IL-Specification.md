# Opcodes:

Byte | Code                  | English              | Description
---- | --------------------- | -------------------- | --------------------------------------------
0x00 | `NOOP`                | No Operation         | Nothing
0x01 | `PUSH [type] [value]` | Push                 | Push `value` of type `type` to the stack
0x02 | `DELE`                | Delete               | Delete the top off the stack
0x03 | `SWAP`                | Swap                 | Swap the top two elements on the stack
0x04 | `CAST [type]`         | Cast                 | Pop the top and cast it to `type`
0x05 | `DUPE`                | Duplicate            | Duplicate the item on top of the stack
0x06 | `CMPE`                | Compare Equal        | Push `pop() == pop()`
0x07 | `CMPG`                | Compare Greater Than | Push `pop() > pop()`
0x08 | `CMPL`                | Compare Less Than    | Push `pop() < pop()`
0x09 | `LABL [name]`         | Label                | Define a label
0x0A | `FUNC [name]`         | Function             | Define a function
0x0B | `RETN`                | Return               | Return
0x0C | `CALL [name]`         | Call                 | Call a function (label)
0x0D | `CALS [types]`        | Call Stack           | Pop a function off the stack and call it
0x0E | `JUMP [label]`        | Jump                 | Jump to a label
0x0F | `JEQZ [label]`        | Jump Equal Zero      | Jump to a label if `pop() == 0`
0x10 | `JNEZ [label]`        | Jump Not Equal Zero  | Jump to a label if `pop() != 0`
0x11 | `LLOC [name]`         | Load Local           | Push local named `name`
0x12 | `SLOC [name]`         | Store Local          | Pop and store local named `name`
0x13 | `ADRL [name]`         | Address Local        | Push address of local named `name`
0x14 | `LARG [name]`         | Load Argument        | Push argument named `name`
0x15 | `SARG [name]`         | Store Argument       | Pop and store argument named `name`
0x16 | `ADRA [name]`         | Address Argument     | Push address of argument named `name`
0x17 | `LGLO [name]`         | Load Global          | Push global named `name`
0x18 | `SGLO [name]`         | Store Global         | Pop and store global named `name`
0x19 | `ADRG [name]`         | Address Global       | Push address of global named `name`
0x1A | `IADD`                | Integer Add          | Push `pop() + pop()`
0x1B | `FADD`                | Float Add            | Push `pop() + pop()`
0x1C | `ISUB`                | Integer Subtract     | Push `pop() - pop()`
0x1D | `FSUB`                | Float Subtract       | Push `pop() - pop()`
0x1E | `IMUL`                | Integer Multiply     | Push `pop() * pop()`
0x1F | `FMUL`                | Float Multiply       | Push `pop() * pop()`
0x20 | `IDIV`                | Integer Divide       | Push `pop() / pop()`
0x21 | `FDIV`                | Float Divide         | Push `pop() / pop()`
0x22 | `IMOD`                | Integer Remainder    | Push `pop() % pop()`
0x23 | `FMOD`                | Float Remainder      | Push `pop() % pop()`
0x24 | `INEG`                | Integer Negate       | Push `-pop()`
0x25 | `FNEG`                | Float Negate         | Push `-pop()`
0x26 | `BSHL`                | Bitwise Left Shift   | Push `pop() << pop()`
0x27 | `BSHR`                | Bitwise Right Shift  | Push `pop() >> pop()`
0x28 | `BAND`                | Bitwise And          | Push `pop() & pop()`
0x29 | `BWOR`                | Bitwise Or           | Push `pop() or pop()`
0x2A | `BXOR`                | Bitwise Xor          | Push `pop() ^ pop()`
0x2B | `READ`                | Read                 | Pop a pointer, push the value at it
0x2C | `WRIT`                | Write                | Pop a pointer `p`, pop `a`, write `a` to `p`

# Types

Bits   | Hex | Type   | Description
------ | --- | ------ | --------------------------------------------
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
0b1010 | 0xA | `bool` | 1 byte, `0` if false (true is anything else)
0b1011 | 0xB | `str`  | pointer to length: u32, chars: u8[]
0b1100 | 0xC | `ptr`  | pointer: system dependent size
0b1101 | 0xD | **?**  | _reserved_
0b1110 | 0xE | **?**  | _reserved_
0b1111 | 0xF | `void` | 0 bytes

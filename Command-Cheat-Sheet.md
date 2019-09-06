Useful for reminders as to exactly what does what.

BIN | HEX | Char | Name | Function
------ | --- | --- | ------------- | ----------------------------------------------------
`0000` | `0` | `#` | VALUE | Instead of reading the next command as a command, take its hexadecimal code and tack<sup>1</sup> that value to the disc value.
`0001` | `1` | `,` | NEXT | Look at the next disc value.
`0010` | `2` | `{` | REMEMBER | This will record the current and last disc values. The last disc value is an index in the code, and the current disc value is a length.<sup>2</sup> Used in conjunction with `}` COMMIT.
`0011` | `3` | `}` | COMMIT | Used in conjunction with `{` REMEMBER. It overwrites the range remembered by REMEMBER with the disc value.
`0100` | `4` | `~` | NOT | Performs a __bitwise not__ with the disc value.
`0101` | `5` | `^` | XOR | Operation. Performs a __bitwise exclusive or__.
`0110` | `6` | `&` | AND | Operation. Performs a __bitwise and__.
`0111` | `7` | `/`<sup>3</sup> | OR | Operation. Performs a __bitwise or__.
`1000` | `8` | `<` | LSHIFT | Operation. Performs a __left bit shift__, treating the previous disc value as the operand and the second disc value as the number of repetitions. (The value is unsigned.)
`1001` | `9` | `>` | RSHIFT | Operation. Performs a __right bit shift__, treating the previous disc value as the operand and the second disc value as the number of repetitions. (The value is unsigned.)
`1010` | `A` | `@` | IF-GOTO | Jumps the pointer in the script to the location at the disc value if the LAST disc value exists<sup>4</sup>. This acts as an operation, returning 0.
`1011` | `B` | `=` | IF-THREAD | Creates a new thread at the location at the disc value if the LAST disc value exists.<sup>4</sup>. The new thread has an empty disc. This acts as an operation (for the main thread), returning the index of the new thread.
`1100` | `C` | `:` | READ | Operation. Acts similarly to REMEMBER, but instead of recording the index and length for COMMIT, it reads the value at that location for that length.
`1101` | `D` | `%` | PORT | Changes the hardware device with which to perform I/O functions with.<sup>5</sup>
`1110` | `E` | `[` | INPUT | Take a single character of input.<sup>6</sup>
`1111` | `F` | `]` | OUTPUT | Display the current disc value as a character in any format.
`????` | `?` | `_` | UNDEFINED | Replaced with 4 arbitrary<sup>7</sup> bits at compile time.
`----` | `-` | `'` | COMMENT | Ignores all characters between this and the next COMMENT.
`----` | `-` | `*` | TODO | Stops compilation. Some interpreters allows the user to continue by replacing them with UNDEFINED.

<sup>1</sup>It performs a left-shift on the current disc value by 4, and then performs an OR operation with the new and old values.

<sup>2</sup>This really means how many *more* bits are being looked at, so if the second operand is `3` then 4 bits will be taken, and if it is `0` then 1 bit will be taken.
Values above `3F`, which handles 64 bits, will always return 0.

<sup>3</sup>`|` is conventional, but this language is anything but.

<sup>4</sup>Is not 0.

<sup>5</sup>Does nothing in this version.

<sup>6</sup>Though it requests an entire string from the user, and appends `NUL` to that string.

<sup>7</sup>Compiler defined.
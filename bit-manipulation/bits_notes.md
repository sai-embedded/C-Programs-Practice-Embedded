# Bit Manipulation in C

Bit manipulation is one of the most important skills in embedded firmware because hardware registers are organized as **bits and bit fields**.

A single register may contain configuration for:

* GPIO direction/output
* interrupt enable/status
* timers
* UART/SPI/I2C configuration
* peripheral enable bits
* operating modes
* status flags

Firmware usually needs to modify **only selected bits while preserving all unrelated bits**.

---

# 1. Bitwise Operators

| Operator | Meaning     | Common Firmware Use           |
| -------- | ----------- | ----------------------------- |
| `&`      | AND         | Check, mask, clear bits       |
| `\|`     | OR          | Set bits                      |
| `^`      | XOR         | Toggle bits                   |
| `~`      | NOT         | Invert bits/create clear mask |
| `<<`     | Left shift  | Move bits/masks left          |
| `>>`     | Right shift | Move/extract fields           |

---

# 2. Truth Tables

## AND `&`

```text
0 & 0 = 0
0 & 1 = 0
1 & 0 = 0
1 & 1 = 1
```

Useful rule:

```text
bit & 1 → preserve bit
bit & 0 → clear bit
```

Therefore AND is useful for:

* checking bits
* extracting fields
* clearing selected bits

---

## OR `|`

```text
0 | 0 = 0
0 | 1 = 1
1 | 0 = 1
1 | 1 = 1
```

Useful rule:

```text
bit | 1 → set bit
bit | 0 → preserve bit
```

Therefore OR is useful for **setting bits**.

---

## XOR `^`

```text
0 ^ 0 = 0
0 ^ 1 = 1
1 ^ 0 = 1
1 ^ 1 = 0
```

Useful rule:

```text
bit ^ 1 → toggle bit
bit ^ 0 → preserve bit
```

Therefore XOR is useful for **toggling bits**.

---

## NOT `~`

NOT flips every bit:

```text
0 → 1
1 → 0
```

Example:

```text
0010 0000

~0010 0000

1101 1111
```

This is commonly used while clearing bits.

---

# 3. What Is a Bit Mask?

A **mask** is a value whose `1` bits identify the positions we want to operate on.

For example:

```text
0010 0000
```

has a `1` at bit 5.

Therefore it can be used to target **bit 5**.

A common way to create this mask is:

```c
1u << 5
```

Starting with:

```text
0000 0001
```

shift left 5 positions:

```text
0010 0000
```

Therefore:

```c
uint32_t mask = 1u << 5;
```

produces:

```text
mask = 0x20
```

---

# 4. Why Use `1u`?

Prefer:

```c
1u << pos
```

instead of:

```c
1 << pos
```

The `u` makes the value unsigned.

Embedded register manipulation is normally performed using unsigned integers because bit operations are more predictable.

Also prefer fixed-width types:

```c
#include <stdint.h>

uint8_t
uint16_t
uint32_t
uint64_t
```

For example:

```c
uint32_t reg;
```

---

# 5. Set a Bit

To make a selected bit `1`:

```c
reg |= (1u << pos);
```

## Example

Input:

```text
reg = 1000 0001
pos = 5
```

Mask:

```text
0010 0000
```

Perform OR:

```text
reg   = 1000 0001
mask  = 0010 0000
        ---------
result= 1010 0001
```

Expected output:

```text
1010 0001
```

Only bit 5 changed to `1`.

### Pattern

```c
reg |= mask;
```

---

# 6. Clear a Bit

To make a selected bit `0`:

```c
reg &= ~(1u << pos);
```

## Example

Input:

```text
reg = 1010 0001
pos = 5
```

First create the mask:

```text
0010 0000
```

Invert it:

```text
1101 1111
```

AND:

```text
reg    = 1010 0001
~mask  = 1101 1111
         ---------
result = 1000 0001
```

Expected output:

```text
1000 0001
```

Only bit 5 was cleared.

### Pattern

```c
reg &= ~mask;
```

---

# 7. Toggle a Bit

To invert a selected bit:

```c
reg ^= (1u << pos);
```

If the bit is:

```text
0 → becomes 1
1 → becomes 0
```

Example:

```text
reg  = 1000 0001
mask = 0010 0000
       ---------
       1010 0001
```

Toggle again:

```text
1010 0001
0010 0000
---------
1000 0001
```

---

# 8. Check a Bit

To check whether a bit is set:

```c
if ((reg & (1u << pos)) != 0u)
{
    // bit is set
}
```

## Example

Input:

```text
reg = 1010 0000
pos = 5
```

Mask:

```text
0010 0000
```

AND:

```text
1010 0000
0010 0000
---------
0010 0000
```

The result is non-zero.

Therefore:

```text
bit 5 is SET
```

---

## Important Interview Detail

This:

```c
reg & (1u << 5)
```

does not necessarily return:

```text
1
```

It returns either:

```text
0x00
```

or:

```text
0x20
```

because bit 5 has value `2^5 = 32`.

If you specifically want `0` or `1`:

```c
uint32_t bit = (reg >> pos) & 1u;
```

---

# 9. Four Fundamental Operations

Memorize these:

```c
// SET
reg |= (1u << pos);

// CLEAR
reg &= ~(1u << pos);

// TOGGLE
reg ^= (1u << pos);

// CHECK
if ((reg & (1u << pos)) != 0u)
{
}
```

Memory rule:

```text
SET     → OR
CLEAR   → AND + NOT
TOGGLE  → XOR
CHECK   → AND
```

---

# 10. Multiple Bits

A mask can target multiple bits.

Suppose we want bits:

```text
2, 4 and 7
```

Create:

```c
uint32_t mask =
    (1u << 2) |
    (1u << 4) |
    (1u << 7);
```

Then:

```c
reg |= mask;      // set all
reg &= ~mask;     // clear all
reg ^= mask;      // toggle all
```

---

# 11. Bits vs Bit Fields

A **bit** is one binary position:

```text
bit 5
```

A **bit field** contains multiple consecutive bits.

Example register:

```text
bit:  15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0
      -----------------------------------------
      xxxx xxxx    M  M M M    xxxx xxxx
                  [11:8]
```

Suppose bits `[11:8]` represent:

```text
MODE
```

This field has:

```text
width = 4 bits
position = 8
```

The field can represent values:

```text
0000 → 0
0001 → 1
...
1111 → 15
```

---

# 12. Creating a Field Mask

For bits `[11:8]`, we want:

```text
0000 1111 0000 0000
```

which is:

```text
0x0F00
```

One simple way:

```c
uint32_t mask = 0x0Fu << 8;
```

Why `0x0F`?

```text
0xF = 1111
```

Then move those four `1`s to bit 8.

---

# 13. Generic Field Mask

Sometimes the interviewer gives:

```text
position
width
```

instead of a fixed field such as `[11:8]`.

Example:

```c
uint32_t pos   = 8;
uint32_t width = 4;
```

We need:

> four consecutive `1`s starting at bit 8.

The generic formula is:

```c
uint32_t mask =
    ((1u << width) - 1u) << pos;
```

Do not memorize this blindly.

Think of it in two steps.

---

## Step 1 — WIDTH creates the 1s

For:

```text
width = 4
```

start:

```text
0000 0001
```

Shift by 4:

```text
0001 0000
```

Subtract one:

```text
0001 0000
-        1
---------
0000 1111
```

So:

```c
(1u << width) - 1u
```

creates:

```text
width number of 1s
```

Examples:

```text
width = 1 → 0001
width = 2 → 0011
width = 3 → 0111
width = 4 → 1111
```

---

## Step 2 — POSITION moves those 1s

We have:

```text
0000 0000 0000 1111
```

But:

```text
pos = 8
```

Therefore:

```text
0000 0000 0000 1111 << 8

=

0000 1111 0000 0000
```

Result:

```text
mask = 0x0F00
```

### Mental rule

> **WIDTH creates the 1s. POSITION moves the 1s.**

---

# 14. Extract a Bit Field

Now use a complete example.

Input register:

```c
uint32_t reg = 0x0000ABCD;
```

Binary:

```text
A    B    C    D
1010 1011 1100 1101
```

Break it into fields:

```text
bits [15:12] = A = 1010
bits [11:8]  = B = 1011
bits [7:4]   = C = 1100
bits [3:0]   = D = 1101
```

Suppose we want to extract bits:

```text
[11:8]
```

Expected result:

```text
0xB
```

because those bits contain:

```text
1011
```

---

## Step 1 — Mask the register

Mask:

```text
0000 1111 0000 0000
```

Register:

```text
1010 1011 1100 1101
```

AND:

```text
reg   = 1010 1011 1100 1101
mask  = 0000 1111 0000 0000
        -------------------
        0000 1011 0000 0000
```

Result:

```text
0x0B00
```

Why AND with the mask?

Because:

```text
mask bit = 1 → preserve register bit
mask bit = 0 → remove unrelated register bit
```

So:

```c
reg & mask
```

means:

> Keep only the field I care about.

---

## Step 2 — Shift the field down

The field is currently at bits `[11:8]`.

Shift right 8:

```text
0000 1011 0000 0000
>> 8
-------------------
0000 0000 0000 1011
```

Therefore:

```text
value = 0xB
```

Code:

```c
uint32_t value = (reg & mask) >> pos;
```

Expected:

```text
reg   = 0xABCD
field = [11:8]

value = 0xB
```

### Mental rule

> **Extract = MASK → SHIFT DOWN**

---

# 15. Why Not Just Shift?

If we did only:

```c
uint32_t value = reg >> 8;
```

then:

```text
0xABCD >> 8 = 0xAB
```

But we wanted:

```text
0xB
```

The `A` belongs to bits `[15:12]`, not our field.

Therefore the mask removes unrelated bits.

---

# 16. Clear an Entire Field

Suppose again:

```text
reg = 0xABCD
```

and field:

```text
bits [11:8]
```

Mask:

```text
0x0F00
```

To clear the field:

```c
reg &= ~mask;
```

Mask:

```text
0000 1111 0000 0000
```

Invert:

```text
1111 0000 1111 1111
```

AND:

```text
reg    = 1010 1011 1100 1101
~mask  = 1111 0000 1111 1111
         -------------------
         1010 0000 1100 1101
```

Expected:

```text
0xABCD
   ↓

0xA0CD
```

Only field `[11:8]` becomes zero.

---

# 17. Replace a Bit Field

Suppose:

```text
reg = 0xABCD
```

Current field `[11:8]`:

```text
B
```

We want to replace it with:

```text
5
```

Expected final register:

```text
0xA5CD
```

This is one of the most important embedded interview patterns.

---

## Step 1 — Clear old field

```c
reg & ~mask
```

Result:

```text
0xA0CD
```

Binary:

```text
1010 0000 1100 1101
```

Now the target field is empty.

---

## Step 2 — Limit the new value to field width

Field width:

```text
4 bits
```

Therefore the allowed value mask is:

```text
1111 = 0xF
```

New value:

```text
value = 5 = 0101
```

Perform:

```c
value & 0x0Fu
```

Result:

```text
0101
```

This prevents an oversized value from affecting neighboring bits.

---

## Step 3 — Move value to field position

```c
(value & 0x0Fu) << 8
```

Binary:

```text
0000 0000 0000 0101
<< 8
-------------------
0000 0101 0000 0000
```

Result:

```text
0x0500
```

---

## Step 4 — OR with cleared register

Cleared register:

```text
1010 0000 1100 1101
```

New field:

```text
0000 0101 0000 0000
```

OR:

```text
1010 0000 1100 1101
0000 0101 0000 0000
-------------------
1010 0101 1100 1101
```

Result:

```text
0xA5CD
```

Exactly what we wanted.

---

# 18. Complete Replace Formula

A clear version is:

```c
uint32_t field_mask = (1u << width) - 1u;

reg =
    (reg & ~(field_mask << pos)) |
    ((value & field_mask) << pos);
```

For:

```text
reg   = 0xABCD
width = 4
pos   = 8
value = 0x5
```

Expected output:

```text
reg = 0xA5CD
```

---

# 19. Why Do We Use `& mask` During Extract and Replace?

This is an important conceptual distinction.

## During extraction

```c
reg & mask
```

means:

> Keep only the desired bits from the register.

Example:

```text
ABCD
 ↓

0B00
```

Then shift:

```text
0B00 >> 8 = B
```

---

## During replacement

```c
value & field_mask
```

means:

> Allow only as many bits as the field can hold.

Example:

Field width:

```text
4
```

but somebody passes:

```text
value = 0x35
```

Binary:

```text
0011 0101
```

Only the lower four bits should enter the field:

```text
0101
```

So:

```text
0x35 & 0x0F
=
0x05
```

This protects neighboring register bits.

---

# 20. Read-Modify-Write

Hardware register updates frequently follow:

```text
READ
 ↓
MODIFY selected bits
 ↓
WRITE
```

Example:

```c
uint32_t temp;

temp = REG;

temp &= ~(0x3u << 4);
temp |=  (0x2u << 4);

REG = temp;
```

This is called:

> **Read-Modify-Write (RMW)**

The goal is to modify selected bits while preserving unrelated register contents.

---

# 21. Example Read-Modify-Write

Suppose:

```text
REG = 1011 0110
```

We want bits `[5:4]` to become:

```text
10
```

Mask for two bits:

```text
0011 0000
```

Clear:

```text
1011 0110
1100 1111
---------
1000 0110
```

Insert:

```text
10 << 4
=
0010 0000
```

OR:

```text
1000 0110
0010 0000
---------
1010 0110
```

Final result:

```text
1010 0110
```

Only bits `[5:4]` changed.

---

# 22. Hardware Register Warning

Do not assume normal read-modify-write is safe for every hardware register.

Some registers may contain:

* write-one-to-clear bits
* write-only bits
* read side effects
* hardware-updated status bits
* reserved bits
* dedicated SET/CLEAR registers

Always check the peripheral datasheet/reference manual.

For example, a hardware peripheral may provide:

```text
GPIO_SET_REG
GPIO_CLEAR_REG
```

instead of requiring a normal RMW operation.

---

# 23. Left Shift

```c
x << n
```

moves bits left by `n` positions.

Example:

```text
0000 0011 = 3

<< 2

0000 1100 = 12
```

For suitable unsigned values, left shifting by `n` corresponds to multiplying by:

```text
2^n
```

Example:

```text
3 << 2 = 12
```

---

# 24. Right Shift

```c
x >> n
```

moves bits right.

Unsigned example:

```text
1100 0000

>> 2

0011 0000
```

For unsigned integers, this corresponds to integer division by:

```text
2^n
```

when interpreted numerically.

---

## Signed Shift Warning

Do not assume right shift always inserts zeros for signed negative values.

For negative signed integers, right-shift behavior is implementation-defined in C.

For register manipulation, prefer unsigned fixed-width values such as:

```c
uint32_t
```

---

# 25. Useful `BIT()` Macro

Many embedded projects define:

```c
#define BIT(n) (1u << (n))
```

Then:

```c
reg |= BIT(5);

reg &= ~BIT(5);

reg ^= BIT(5);

if ((reg & BIT(5)) != 0u)
{
}
```

This improves readability.

---

# 26. Generic Field Helper

Conceptually:

```c
uint32_t create_mask(uint32_t pos,
                     uint32_t width)
{
    return ((1u << width) - 1u) << pos;
}
```

Example:

```text
pos   = 8
width = 4
```

Output:

```text
0x00000F00
```

Another example:

```text
pos   = 5
width = 3
```

Width creates:

```text
111
```

Shift to position 5:

```text
111 << 5
```

Result:

```text
1110 0000
```

Therefore mask covers:

```text
bits [7:5]
```

---

# 27. Generic Mask Edge Case

For a 32-bit type:

```c
1u << 32
```

is not valid.

A shift amount greater than or equal to the width of the type causes undefined behavior.

Therefore this formula:

```c
(1u << width) - 1u
```

must be handled carefully when:

```text
width == 32
```

for a 32-bit `unsigned int`.

Interview code should validate:

```text
width > 0
pos < register width
pos + width <= register width
```

and specially handle a full-width field when needed.

---

# 28. Common Interview Mistakes

## Mistake 1 — Clearing using OR

Wrong:

```c
reg |= ~(1u << pos);
```

Correct:

```c
reg &= ~(1u << pos);
```

---

## Mistake 2 — Expecting check operation to return `1`

```c
reg & (1u << 5)
```

returns:

```text
0
```

or:

```text
0x20
```

not necessarily `1`.

Use:

```c
(reg & (1u << 5)) != 0u
```

---

## Mistake 3 — Replacing a field using only OR

Wrong:

```c
reg |= value << pos;
```

Why?

Because existing `1` bits in the old field may remain set.

Correct pattern:

```text
CLEAR OLD FIELD
+
INSERT NEW FIELD
```

---

## Mistake 4 — Allowing value to spill outside field

Risky:

```c
reg |= value << pos;
```

Better:

```c
(value & field_mask) << pos
```

because the value is first restricted to the allowed field width.

---

## Mistake 5 — Using signed values unnecessarily

Prefer:

```c
1u
uint32_t
```

for register manipulation.

---

## Mistake 6 — Forgetting hardware register semantics

Never blindly apply RMW to every hardware register.

Read the datasheet.

---

# 29. Interview Questions

## Why is bit manipulation important in embedded firmware?

Hardware registers are organized as bits and bit fields. Bit masks allow firmware to modify or inspect specific register fields while preserving unrelated register bits.

---

## How do you set bit `n`?

```c
reg |= (1u << n);
```

---

## How do you clear bit `n`?

```c
reg &= ~(1u << n);
```

---

## How do you toggle bit `n`?

```c
reg ^= (1u << n);
```

---

## How do you check bit `n`?

```c
if ((reg & (1u << n)) != 0u)
```

---

## How do you extract bits `[11:8]`?

```c
uint32_t value =
    (reg & (0x0Fu << 8)) >> 8;
```

Or equivalently:

```c
uint32_t value =
    (reg >> 8) & 0x0Fu;
```

Example:

```text
reg = 0xABCD

bits [11:8] = B

output = 0xB
```

---

## How do you replace bits `[11:8]` with `5`?

Input:

```text
reg = 0xABCD
```

Desired:

```text
A B C D
  ↓
A 5 C D
```

Code:

```c
uint32_t field_mask = 0x0Fu;

reg =
    (reg & ~(field_mask << 8)) |
    ((0x5u & field_mask) << 8);
```

Output:

```text
reg = 0xA5CD
```

---

## Why clear a field before setting it?

OR can set `0 → 1`, but it cannot change an existing `1 → 0`.

Therefore the old field must first be cleared before inserting the new value.

---

## What is read-modify-write?

Read the current register, modify only selected bits using masks, then write the result back while preserving unrelated bits.

---

## What does a generic field mask do?

It creates a mask when the field width and position are variable.

```c
((1u << width) - 1u) << pos
```

Think:

```text
width → number of 1s
pos   → where those 1s go
```

---

# 30. Quick Revision Sheet

## Single Bit

```c
SET:
reg |= (1u << pos);

CLEAR:
reg &= ~(1u << pos);

TOGGLE:
reg ^= (1u << pos);

CHECK:
(reg & (1u << pos)) != 0u;
```

---

## Field Mask

```c
uint32_t field_mask =
    (1u << width) - 1u;

uint32_t mask =
    field_mask << pos;
```

Remember:

```text
WIDTH creates 1s
POSITION moves 1s
```

---

## Extract Field

```c
value = (reg & mask) >> pos;
```

Think:

```text
MASK → keep desired field
SHIFT → move field to bit 0
```

---

## Replace Field

```c
reg =
    (reg & ~mask) |
    ((value << pos) & mask);
```

or more explicitly:

```c
uint32_t field_mask =
    (1u << width) - 1u;

reg =
    (reg & ~(field_mask << pos)) |
    ((value & field_mask) << pos);
```

Think:

```text
REGISTER:
clear old field

NEW VALUE:
limit width
shift into position

OR:
combine both
```

---

# 31. Final Mental Model

For a **single bit**:

```text
OR        → SET
AND + NOT → CLEAR
XOR       → TOGGLE
AND       → CHECK
```

For a **bit field**:

```text
MASK        → identify field
SHIFT       → move field
AND         → isolate/limit bits
CLEAR + OR  → replace field
```

For a generic field:

```text
width → how many bits?
pos   → where do they start?
```

Example:

```text
width = 4
pos   = 8

width
 ↓
1111

position
 ↓
1111 << 8

result
 ↓
0000 1111 0000 0000
```

---

# 32. 30-Second Interview Answer

> Hardware registers are organized into individual bits and bit fields, so firmware uses masks and bitwise operators to modify selected fields without disturbing unrelated bits. For one bit I use OR to set, AND with an inverted mask to clear, XOR to toggle, and AND to test. For multi-bit fields I create a mask based on the field width and position, then use masking and shifts to extract the value or clear-and-OR to replace it. For hardware registers I also verify the datasheet before doing read-modify-write because some registers have special semantics such as write-one-to-clear or dedicated set/clear registers.

# Final Rule

> **Do not memorize bit-manipulation formulas without knowing what the `1`s in the mask represent. A mask simply marks the exact bits firmware is allowed to inspect or modify.**

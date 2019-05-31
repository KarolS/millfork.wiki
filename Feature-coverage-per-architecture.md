The following table shows which features are implemented for which CPU architecture.

feature | 6502 | 65816 | Z80 | 8080 | LR35902 | 8086
--|--|--|--|--|--|--
`*`, `*=`                 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | 🐌
signed comparisons        | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | 🐌
stack variables           | ✔️ | ✔️ | ✔️ | 🐌 | 🐌 | ✔️
assembly                  | ✳️<sup>2</sup> | 🚧<sup>3</sup> | ✔️ | ✔️ | 🚧<sup>4</sup> | ❌
other features            | ✔️ | 🐌 | ✔️ | ✔️ | ✔️ | 🚧
optimization              | ✔️ | 🚧<sup>5</sup> | ✔️ | 🚧<sup>6</sup> | 🚧<sup>6</sup> | ❌
assembly syntax colouring | ✔️ | 🚧<sup>5</sup> | ❌ | ❌ | ❌ | ❌

##### Legend:

✔️ – implemented  
📺 – implemented only for subarchitectures that support it natively  
🐌 – implemented, but suboptimal  
✳️ – implemented fully for the base architecture, but partially for extensions  
🚧 – partially implemented  
⚠️ – implemented, but incorrectly  
❌ – not implemented yet  

##### Notes:

1. No hardware support.

2. All 6502, 65SC02 and 65CE02 instructions are supported.  65C02 bit setting/testing instructions and some HuC6280 instructions are not supported.

3. Some instructions and addressing modes are not supported.

4. Instructions with `($FF00+d)` addressing are not supported yet

5. Optimized for the processor in the emulation mode used as an accelerator for a 6502-based system. Doesn't utilize its full capabilities in the native mode.

6. Major missing optimization is elision of stack variables.

#### Further remarks

* Implemented features may require a zeropage register on 6502 targets.

* 65816 code is quite suboptimal. If you're targeting a 65816 machine only, consider using something else for the time being.

* 8086 code is simply a dumb translation from 8080 and is therefore very, very suboptimal. If you're targeting a 8086 machine only, consider using something else for the time being.

* CPU's from the 6800 family might be added in the future.
### Millfork Improvement Roadmap 001:

# SOA Object System

## Classes, pools and handles

Every **class** contains **fields**. For now, the limitation is to byte-sized and word-sized fields.

    class Point {
        word x
        byte y
    }

(Syntax and naming conventions may be subject to change. Unless specified otherwise, all declarations in code examples are assumed to be at the global scope, and all statements that cannot happen at the global scope are assumed to be located within a body of some unspecified function.)

Objects are referred to by 8-bit **handles**. A handle of value 0 is considered a **null handle** and doesn't point to any object:

    Point p
    p = null     // p is physically now 0
    p = Point(0) // the same
    p = 0        // won't compile, a byte is not a point

Actual objects live in **pools**. All pools are fixed-size. All pools join together into one common pool (called a **universe**), of maximum size 255. A single pool can be considered a slice of the universe. The order of pools in a universe is undefined. A universe is implemented as a collection of arrays, called **field arrays**, each for every field of the object. Word-sized fields are split between high and low bytes. The layout those arrays in memory is undefined. Examples below use some concrete pool layout for illustration purposes.

    pool Point triangle [3] // handles 1-3 refer to here
    pool Point quad [4]     // handles 4-7 refer to here
    // effectively, it's the same as:
    // const byte triangle$offset = 1
    // const byte quad$offset = 4
    // array Point$x$hi [7]
    // array Point$x$lo [7]
    // array Point$y [7]

Indexing into those arrays will use the handle minus 1, so using a null handle might read from before the array, giving undefined results.

You can refer to pool elements by the indexing operator:

    p = triangle[0] // equivalent to p = Point(1)

You can create a one-object pool that will give you simpler syntax later

    object Point tmp_point
    p = tmp_point
    // instead of:
    // pool Point tmp_point [1]
    // p = tmp_point[0]

You can access the members of the object via the handle using the `->` operator (binding very tightly and to the left)

    p->x + p->y
    // compiles to:
    // (Point$x$hi[byte(p)-1]:Point$x$lo[byte(p)-1]) + Point$y[byte(p)-1]

## Class hierarchies

Classes can inherit from each other. This is an `is-a` relationship. A class can inherit from multiple other classes. A class inherits all the fields of its parents. If a class inherits a field via multiple parents, it's inherited only once. A class can be **abstract**. A non-abstract class is called a **concrete class**.

    abstract class Object { }
    abstract class HasPosition(Object) {
        Point position
    }
    abstract class HasColour {
        byte colour
    }
    class Background (HasColour) { }
    class Sprite (HasColour, HasPosition) { }
    abstract class Recolourable (HasColour) { }
    class RecolourableSprite (Sprite, Recolourable) { }
    // RecolourableSprite has only one field called `colour`

A graph where all the vertices are classes and all the edges are parent-child relationships is called the class graph. The class graph can be split into one or more connected components. Each of those components is called a class **hierarchy**. Each hierarchy has to have exactly one base class (one class with no superclasses), called a **root class**. In the example above, that class is `Object`. The name of the hierarchy is the same as the name of the root class.

All fields in the hierarchy have to have unique names. If you want to use a field with the same name and the same type in two different unrelated classes, consider creating an abstract class with just that field and inheriting from it. If you want to use a field with the same name but a different type, it's not allowed at all.

A class is called a **leaf class** if it's not abstract and it has no descendants. In the example above there are such classes: `RecolourableSprite` and `Background`

A hierarchy is called a **singular hierarchy** if it contains only one class. The class in a singular hierarchy is never abstract, even if declared otherwise. The `Point` hierarchy described at the beginning is a singular hierarchy.

Every hierarchy has its own universe. Handles to different universes can have the same numerical value, but they will point to different objects.

    Object o
    Sprite s
    Point p
    o == p // won't compile, different hierarchies
    byte(o) == byte(p) // will compile, but it's quite meaningless
    o == s // will compile
    o = s  // will compile, Sprite is a subclass of Object
    s = o  // won't compile, Object is not a subclass of Sprite
    s = Sprite(o) // will compile, but may cause problems later if o doesn't point to a sprite

If a pool contains objects of a non-leaf class, then it needs to account for fields of all possible objects:

    pool Object objects [5]
    // creates arrays called Object$position and Object$colour
    pool Background backgrounds [5]
    // extends the array Object$colour by 5 elements, but not the Object$position array

The compiler tries to order the pools in the universe so that the field arrays are as short as possible. Note that in the example above, the compiler may decide that `backgrounds` contains objects with handles 1–5 and `objects` with 6–10, meaning that `x->colour` will compile to `Object$colour[byte(x)-6]`.

(An optimal pool ordering algorithm is yet to be determined.)

## Type identifiers

Each object may have a **type identifier**. A type identifier is an 8-bit number that identifies the actual runtime class of the object. The value 0 is reserved for uninitialized objects and means that they can be recycled. Abstract classes don't have type identifiers.

From the implementation perspective, it is implemented as a field called `typeid` in all objects of the hierarchy. However, if the program doesn't need type identifiers, then the hierarchy will not have the `typeid` field.

(The type of the `typeid` field is going to be either `byte`, or a hierarchy-specific opaque 8-bit type)

There are two types of type identifiers: **compact identifiers** and **fast identifiers**.

Compact identifiers are required if:

 * the program is using dynamic dispatch for this hierarchy
 
 * a class in this hierarchy has its type identifier overridden by the programmer:  
`class Thing @1 { }`

Fast identifiers are required if:

 * the program is using runtime type checks for this hierarchy

Any identifiers are required if:

* the program is using the `typeid` field explicitly for this hierarchy

* the program is using object allocation mechanism for this hierarchy(described later)

Note that a non-singular hierarchy doesn't necessarily need identifiers.

If the hierarchy needs any kind of identifiers, but doesn't need particularly either compact or fast identifiers, then compact identifiers are chosen. If the hierarchy needs both compact and fast identifiers, then the `typeid` field contains compact identifiers and a translation table is created that translates them to fast identifiers during type checks.

A hierarchy that uses identifiers can contain maximum of 255 concrete classes. Fast identifiers are more limiting, so they may fail to compile at even lower class counts. This is due to the fact that compact identifiers are consecutive byte values, starting from 1 (unless overridden), while fast identifiers are bitmasks (see: _Near Optimal Hierarchical Encoding of Types_ by A. Krall, J. Vitek & R.N. Horspool, 1997)

A runtime typecheck is `x` points to an object of type `T` in hierarchy `H` may be implemented as follows:

* if `typeid` is a fast identifier:  
`H$typeid[byte(x)-1] & T$fasttypeid == T$fasttypeid`

* if `typeid` is a compact identifier:  
`H$typeid$xlat[H$typeid[byte(x)-1]] & T$fasttypeid == T$fasttypeid`

## Manual object allocation

TODO

## Virtual method dispatch

TODO

## Garbage collection

TODO
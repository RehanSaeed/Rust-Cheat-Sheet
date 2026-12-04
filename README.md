# Scalar Types

## Boolean

```rust
let boolean: bool = true;
```

## Integers

| Length                                 | Signed  | Unsigned |
| -------------------------------------- | ------- | -------- |
| 8-bit                                  | `i8`    | `u8`     |
| 16-bit                                 | `i16`   | `u16`    |
| 32-bit                                 | `i32`   | `u32`    |
| 64-bit                                 | `i64`   | `u64`    |
| 128-bit                                | `i128`  | `u128`   |
| Architecture-dependent (pointer-sized) | `isize` | `usize`  |

```rust
let number: i32 = 1;
```

## Floating Point

| Length | Type  | Precision |
| ------ | ----- | --------- |
| 32-bit | `f32` | Single    |
| 64-bit | `f64` | Double    |

```rust
let floating_point: f64 = 1.5;
```

## Characters

```rust
let character: char = 'A';
```

# Compound Types

## Tuples

```rust
let tuple = ('A', 1, 1.5);
```

## Arrays

```rust
let array = [1, 2, 3];
let array: [i32; 3] = [1, 2, 3];
```

# Custom Types

## Structs

```rust
struct Coffee {
    id: i64,
    name: String,
}

let coffee = Coffee {
    id: 123, 
    name: String::from("Latte"),
};
```

## Enumerations

```rust
enum CoffeeType {
    Hot,
    Iced,
}

enum CoffeeType2 {
    Hot(f32),
    Iced(f32),
}

let coffee_type: CoffeeType = CoffeeType::Hot;
```
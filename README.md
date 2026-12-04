# Rust Cheat Sheet

## Variables

```rust
let foo: i32 = 1;     // Immutable variable
let mut foo: i32 = 1; // Mutable variable
const foo: i32 = 1;   // Constant variable
```

## Scalar Types

### Boolean

```rust
let boolean: bool = true;
```

### Integers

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

### Floating Point

| Length | Type  | Precision |
| ------ | ----- | --------- |
| 32-bit | `f32` | Single    |
| 64-bit | `f64` | Double    |

```rust
let floating_point: f64 = 1.5;

let floor: f64 = floating_point.floor();   // Round down
let ceiling: f64 = floating_point.ceil();  // Round up
let rounded: f64 = floating_point.round(); // Round up or down

let cast_integer: f64 = 123 as f64;
```

### Characters

```rust
let character: char = 'A';
```

## Compound Types

### Tuples

```rust
let tuple = ('A', 1, 1.5);

let character: char = tuple.0;
let (character, integer, floating_point) = tuple;
```

### Arrays

```rust
let array = [1, 2, 3];
let array: [i32; 3] = [1, 2, 3];
let array: [i32; 10] = [1; 10]; // Initialize all 10 numbers with 1

let item = array[0];
let length = array.len();
```

## Strings

```rust
let parsed_integer: i32 = "123".parse().unwrap();
let string: String = parsed_integer.to_string();

let uppercase_bool: bool = string.chars().all(char::is_uppercase);
let lowercase_bool: bool = string.chars().all(char::is_lowercase);
let lowercase: String = string.to_ascii_lowercase();
```

## Custom Types

### Structs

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

### Enumerations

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

## Console

```rust
let integer: i32 = 1;
println!("Integer {}", integer);
```

## For Loops

```rust
let array: [i32; 3] = [1, 2, 3];
for i in array {
    // 
}
```




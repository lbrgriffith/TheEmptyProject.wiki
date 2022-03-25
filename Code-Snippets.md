Welcome to the TheEmptyProject wiki!

How to determine the length of Vector:

```rust

use std::env;

fn main() {
    let args: Vec<_> = env::args().collect();
    if args.len() > 1 {
        println!("The first argument is {}", args[1]);
    }
}
```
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

## Command-liner Parser
I want to create a command-line parser, with all of the bells and whistles. 

It would see I will add a dependency to the project:
The [Clap](https://docs.rs/clap/latest/clap/) crate is a Command Line Argument Parser for Rust.

They provide some great aspirations:

* Out of the box, users get a polished CLI experience
* Including common argument behavior, help generation, suggested fixes for users, colored output, shell completions, etc
* Flexible enough to port your existing CLI interface
* However, we won’t necessarily streamline support for each use case
* Reasonable parse performance
* Resilient maintainership, including
* Willing to break compatibility rather than batching up breaking changes in large releases
* Leverage feature flags to keep to one active branch
* Being under WG-CLI to increase the bus factor
* We follow semver and will wait about 6-9 months between major breaking changes
* We will support the last two minor Rust releases (MSRV, currently 1.54.0)



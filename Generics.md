The program demonstrates how to use generic for struct, impl and traits:

```rust
use std::fmt::Debug;

#[derive(Debug)]
struct Person<T> {
    id: T,
    name: String,
}

impl <T> Person<T> {
    fn print_id (&self) where T: Debug {
        println!("{} id is {:?}", self.name, self.id);
    }
}

trait Describe<T> {
    fn get_id (&self) -> T where T: Copy;
}

impl<T> Describe<T> for Person<T> {
    fn get_id (&self) -> T where T: Copy {
        self.id
    }
}

fn main() {
    let p1: Person<&'static str> = Person {
        name: String::from("Alpha"),
        id: "1",
    };
    p1.print_id();
    println!("The id is {:?}", p1.get_id());

    let p2: Person<i32> = Person {
        name: String::from("Beta"),
        id: 2,
    };
    p2.print_id();
    println!("The id is {:?}", p2.get_id());
}
```

Output:

```bash
Alpha id is "1"
The id is "1"
Beta id is 2
The id is 2
```
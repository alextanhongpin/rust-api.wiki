The program demonstrates how to propagate error using the `?` operator:

```rust
fn private_read_data (i: u8) -> Result<&'static str, &'static str> {
    match i {
        0 => Err("An error occured"),
        1 => Ok("Got result"),
        _ => Err("nothng"),
    }
}

fn read_data(i: u8) -> Result<&'static str, &'static str> {
    let data = private_read_data(i)?;
    println!("got something: {:?}", data);
    Ok(data)
}


fn main() {
    let data = read_data(0);
    println!("{:?}", data);

    let data = read_data(1);
    println!("{:?}", data);
}
```

Output:

```bash
Err("An error occured")
got something: "Got result"
Ok("Got result")
```
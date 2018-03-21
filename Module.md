
Create a new `car` module under `src/car/mod.rs`:

```rust
// src/car/mod.rs

// Set to public
pub struct CarService {
	cost: f64
}

// impl does not need to be public, but the functions must be set to public
impl CarService {
	pub fn new(cost: f64) -> Self {
		CarService{
			cost
		}
	}
	pub fn charge(&self) -> &f64 {
		&self.cost
	}
}
```

To call this in `main.rs`:

```rust
// main.rs

mod car;

use car::CarService;

fn main() {
  let newCar = CarService::new(4.50);
  let cost = newCar.charge();
  println!("got charged: {}", cost);
}


```

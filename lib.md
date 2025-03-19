# lib (src)

Path: `src/lib.rs`

## Table of Contents

* [mod err](#mod-err)
* [mod opt](#mod-opt)
* [mod val](#mod-val)
* [mod prelude](#mod-prelude)
* [struct Cute](#struct-Cute)
* [fn new](#fn-new)
* [fn add](#fn-add)
* [fn get](#fn-get)
* [fn has](#fn-has)
* [fn value](#fn-value)
* [fn pop_raw_value](#fn-pop_raw_value)
* [fn raw_values](#fn-raw_values)
* [fn parse](#fn-parse)
* [fn parse_env](#fn-parse_env)

## Public Items

### mod err

#### Definition

```rust
pub mod err;
```

### mod opt

#### Definition

```rust
pub mod opt;
```

### mod val

#### Definition

```rust
pub mod val;
```

### mod prelude

#### Definition

```rust
pub mod prelude {
    pub use crate::opt::*;
    pub use crate::val::*;
    pub use crate::Cute;
}
```

### struct Cute

#### Definition

```rust
pub struct Cute<S: State> {
    opts: Vec<Box<dyn StateOpt<S = S>>>,
    values: HashMap<S, Vec<String>>,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
    // ... function body
}
```

### fn add

#### Definition

```rust
    pub fn add(&mut self, arg: impl StateOpt<S = S> + 'static) -> &mut Self {
        self.opts.push(Box::new(arg));
```

### fn get

#### Definition

```rust
    pub fn get(&self, s: S) -> Option<&dyn StateOpt<S = S>> {
        self.opts.iter().find(|v| v.state() == &s).map(|v| &**v)
    }

    pub fn has(&self, s: S) -> bool {
    // ... function body
}
```

### fn has

#### Definition

```rust
    pub fn has(&self, s: S) -> bool {
        self.opts.iter().any(|v| v.state() == &s)
    }

    pub fn value<V: ValueParser>(&self, s: S) -> Result<V::Out<'_>, V::Error> {
    // ... function body
}
```

### fn value

#### Definition

```rust
    pub fn value<V: ValueParser>(&self, s: S) -> Result<V::Out<'_>, V::Error> {
        let val = self.values.get(&s).and_then(|v| v.first());
```

### fn pop_raw_value

#### Definition

```rust
    pub fn pop_raw_value(&mut self, s: S) -> Result<String, Error> {
        self.values
            .get_mut(&s)
            .and_then(|v| v.pop())
            .ok_or_else(|| Error::Value(format!("{s:?}")))
    }

    pub fn raw_values(&self, s: S) -> Result<&[String], Error> {
    // ... function body
}
```

### fn raw_values

#### Definition

```rust
    pub fn raw_values(&self, s: S) -> Result<&[String], Error> {
        self.values
            .get(&s)
            .map(|v| v.as_ref())
            .ok_or_else(|| Error::Value(format!("{s:?}")))
    }

    pub fn parse<I: Iterator>(&mut self, iter: I) -> Result<Vec<String>, Error>
    where
        I::Item: ToString,
    {
    // ... function body
}
```

### fn parse

#### Definition

```rust
    pub fn parse<I: Iterator>(&mut self, iter: I) -> Result<Vec<String>, Error>
    where
        I::Item: ToString,
    {
    // ... function body
}
```

### fn parse_env

#### Definition

```rust
    pub fn parse_env(&mut self) -> Result<Vec<String>, Error> {
        self.parse(std::env::args())
    }
}

#[cfg(test)]
mod tests {
    // ... function body
}
```


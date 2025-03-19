# val (src)

Path: `src/val.rs`

## Table of Contents

* [trait ValueParser](#trait-ValueParser)
* [fn value_or_err](#fn-value_or_err)

## Public Items

### trait ValueParser

#### Definition

```rust
pub trait ValueParser {
    type Error;
    type Out<'a>;

    fn parse(val: Option<&String>) -> Result<Self::Out<'_>, Self::Error>;
}
```

### fn value_or_err

#### Definition

```rust
pub fn value_or_err(val: Option<&String>) -> Result<&String, Error> {
    val.ok_or_else(|| Error::from("Except value, found None"))
}

impl ValueParser for bool {
    // ... function body
}
```


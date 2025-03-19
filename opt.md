# opt (src)

Path: `src/opt.rs`

## Table of Contents

* [trait State](#trait-State)
* [enum Match](#enum-Match)
* [trait StateOpt](#trait-StateOpt)
* [struct Opt](#struct-Opt)
* [fn new](#fn-new)
* [fn switch](#fn-switch)
* [fn option](#fn-option)

## Public Items

### trait State

#### Definition

```rust
pub trait State: Debug + Clone + Eq + Hash + Default {}
```

### enum Match

#### Definition

```rust
pub enum Match<'a> {
    Ok(Option<&'a str>),
    Err,
}
```

### trait StateOpt

#### Definition

```rust
pub trait StateOpt {
    type S: State;

    fn name(&self) -> &str;

    fn state(&self) -> &Self::S;

    fn consume(&self) -> bool {
        true
    }

    fn r#match<'a>(&self, arg: &'a str) -> Match<'a> {
        let matched = arg.starts_with(self.name());

        if matched {
            if let Some((name, val)) = arg.split_once('=') {
                if name == self.name() {
                    Match::Ok(Some(val))
                } else {
                    Match::Err
                }
            } else {
                Match::Ok(None)
            }
        } else {
            Match::Err
        }
    }
}
```

### struct Opt

#### Definition

```rust
pub struct Opt<'a, S> {
    name: &'a str,
    state: S,
    consume: bool,
}
```

### fn new

#### Definition

```rust
    pub fn new(name: &'a str, state: S, consume: bool) -> Self {
        Self {
    // ... function body
}
```

### fn switch

#### Definition

```rust
pub fn switch<S: State>(name: &str, state: S) -> Opt<'_, S> {
    Opt::new(name, state, false)
}

pub fn option<S: State>(name: &str, state: S) -> Opt<'_, S> {
    // ... function body
}
```

### fn option

#### Definition

```rust
pub fn option<S: State>(name: &str, state: S) -> Opt<'_, S> {
    Opt::new(name, state, true)
}
    // ... function body
}
```


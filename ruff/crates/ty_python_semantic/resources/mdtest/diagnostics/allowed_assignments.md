# Allowed assignments

`analysis.allowed-assignments` suppresses `invalid-assignment` for a value-type / declared-type
pair, written in the same spelling the diagnostic displays.

## Disabled by default

```toml
[rules]
missing-type-argument = "ignore"
```

```py
from typing import Generic, TypeVar

T = TypeVar("T")

class Reg(Generic[T]): ...

x: Reg = 1.0  # error: [invalid-assignment]
```

## The pair is allowed

A `declared` entry without type arguments matches an unspecialized generic annotation.

```toml
[rules]
missing-type-argument = "ignore"

[analysis]
allowed-assignments = [{ value = "float*", declared = "Reg" }]
```

```py
from typing import Generic, TypeVar

T = TypeVar("T")

class Reg(Generic[T]): ...

x: Reg = 1.0
y: Reg[int] = 1.0
```

## The match is exact in both halves

A different value type, and a different declared class, still report.

```toml
[rules]
missing-type-argument = "ignore"

[analysis]
allowed-assignments = [{ value = "float*", declared = "Reg" }]
```

```py
from typing import Generic, TypeVar

T = TypeVar("T")

class Reg(Generic[T]): ...
class Other(Generic[T]): ...
class Regex(Generic[T]): ...

x: Reg = 1  # error: [invalid-assignment]
y: Reg = "not a float"  # error: [invalid-assignment]
z: Other = 1.0  # error: [invalid-assignment]
w: Regex = 1.0  # error: [invalid-assignment]
```

## A specialized entry matches only that specialization

```toml
[rules]
missing-type-argument = "ignore"

[analysis]
allowed-assignments = [{ value = "float*", declared = "Reg[int]" }]
```

```py
from typing import Generic, TypeVar

T = TypeVar("T")

class Reg(Generic[T]): ...

x: Reg[int] = 1.0
y: Reg[str] = 1.0  # error: [invalid-assignment]
z: Reg = 1.0  # error: [invalid-assignment]
```

# Modules 3 — Custom Python Module Example

A focused example demonstrating how to create and import a custom Python module.
The project is split into two files: a reusable module (`module.py`) and a driver
script (`main.py`) that consumes it.

## Project Structure

```
Modules_3/
├── module.py   # Reusable module defining suml() and prodl()
└── main.py     # Entry point that imports and exercises the module
```

## Files

### `module.py`

Defines two list-processing functions and a private call counter:

| Symbol | Type | Description |
|---|---|---|
| `suml(the_list)` | function | Returns the sum of all elements in `the_list` |
| `prodl(the_list)` | function | Returns the product of all elements in `the_list` |
| `__counter` | int (private) | Incremented each time either function is called |

The module also includes a self-test block (guarded by `if __name__ == "__main__"`)
that verifies both functions against known results.

### `main.py`

Imports `suml` and `prodl` from `module`, then demonstrates their use:

- Creates a list of five zeros and prints its sum (`0`)
- Creates a list of five ones and prints their product (`1`)

## Requirements

- Python 3.x (no external dependencies)

## Usage

Run the driver script from inside the `Modules_3` directory:

```sh
python main.py
```

Expected output:

```
0
1
```

To run the module's built-in self-tests directly:

```sh
python module.py
```

Expected output:

```
I prefer to be a module, but I can do some tests for you.
True
True
```

## Key Concepts

- **Module creation** — any `.py` file is a valid Python module.
- **Selective import** — `from module import suml, prodl` brings only the needed names into scope.
- **Private variables** — names prefixed with `__` (e.g. `__counter`) are module-private by convention.
- **`__name__` guard** — code under `if __name__ == "__main__"` runs only when the file is executed directly, not when imported.

## License

This project is provided for educational purposes.

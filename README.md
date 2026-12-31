# CoffPy

A small Python compiler and interpreter, written in Python to learn how they work. It follows the series [Building a Python compiler and interpreter](https://mathspp.com/blog/building-a-python-compiler-and-interpreter).

So far it handles additions and subtractions.

## How it works

```
source code  ->  tokenizer  ->  parser  ->  compiler  ->  interpreter
                 tokens         AST         bytecode      result
```

| Stage | File |
|---|---|
| Tokenizer | [`tokenizer.py`](src/coffpy/tokenizer.py) |
| Parser | [`parser.py`](src/coffpy/parser.py) |
| Compiler | [`compiler.py`](src/coffpy/compiler.py) |
| Interpreter, a stack machine | [`interpreter.py`](src/coffpy/interpreter.py) |

## Run the tests

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest
```

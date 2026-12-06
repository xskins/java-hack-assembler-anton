# Java Hack Assembler

**Author:** Anton Lychuk  
**Language:** Java 17  
**Build tool:** Maven

A two-pass assembler for the 16-bit Hack computer used in the [Nand2Tetris](https://www.nand2tetris.org/) course. It translates Hack assembly (`.asm`) files into Hack machine code (`.hack`).

## Features

- A-instructions, such as `@21` and `@LOOP`
- C-instructions, including all standard `comp`, `dest`, and `jump` mnemonics
- Labels, declared as `(LABEL)`
- Predefined symbols (`R0`–`R15`, `SP`, `LCL`, `ARG`, `THIS`, `THAT`, `SCREEN`, `KBD`)
- Variables allocated from RAM address 16
- Whitespace and `//` comments
- Input validation with line-numbered error messages
- Two-pass symbol resolution
- JUnit 5 unit tests

## Requirements

- JDK 17 or newer
- Maven 3.8+

Check your installation:

```bash
java -version
mvn -version
```

## Build and test

```bash
mvn clean test
mvn package
```

## Run

```bash
java -jar target/java-hack-assembler-1.0.0.jar examples/Max.asm
```

The output is written next to the input file with the same base name and the `.hack` extension. For example, `examples/Max.asm` produces `examples/Max.hack`.

You can also specify an explicit output path:

```bash
java -jar target/java-hack-assembler-1.0.0.jar examples/Max.asm build/Max.hack
```

## Project structure

```text
src/
  main/java/assembler/
    Main.java          CLI entry point
    Assembler.java     Two-pass assembly process
    Parser.java        Assembly-line parsing
    Code.java          Mnemonic-to-bit translation
    SymbolTable.java   Predefined, label and variable symbols
  test/java/assembler/
    AssemblerTest.java
examples/
  Add.asm
  Max.asm
  Rect.asm
```

## Assembly process

1. **First pass:** scan the source and record label addresses. Labels do not generate machine instructions.
2. **Second pass:** translate A- and C-instructions. New symbols are allocated consecutively from RAM address 16.
3. **Output:** write one 16-bit binary instruction per line.

## Notes

This implementation follows the standard Hack instruction set. The assembler rejects invalid mnemonics, malformed labels, out-of-range A-instruction values, and unresolved syntax with a source line number.

## License

MIT. See [LICENSE](LICENSE).

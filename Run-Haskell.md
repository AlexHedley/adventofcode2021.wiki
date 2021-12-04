[Haskell in 5 steps](https://wiki.haskell.org/Haskell_in_5_steps)

```bash
$ ghci
GHCi, version 6.12.3: http://www.haskell.org/ghc/  :? for help
Loading package base ... linking ... done.
Prelude>
```

```bash
Prelude> "Hello, World!"
"Hello, World!"
```

```bash
Prelude> putStrLn "Hello World"
Hello World
```

```bash
main = putStrLn "Hello, World!"
```

```bash
$ ghc -o hello hello.hs
```

```bash
$ ./hello
Hello, World!
```

`cabal repl` will start `ghci` with the necessary packages.

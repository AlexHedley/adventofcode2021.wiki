- [haskell](https://www.haskell.org/)

- [ghcup](https://www.haskell.org/ghcup/)

`curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh`

## Add To Path

Open up Terminal.  
Run the following command:  
`sudo nano /etc/paths`  
Enter your password, when prompted.  
Go to the bottom of the file, and enter the path you wish to add.  
> /Users/alexhedley/.cabal/bin  
> /Users/alexhedley/.ghcup/bin  

Hit control-x to quit.  
Enter “Y” to save the modified buffer.  
That’s it!  To test it, in new terminal window, type:  
`echo $PATH`

---

`cabal init`

`mkdir test`

`cd test`

`touch tests.hs`

Add your tests.

Update `.cabal`

```cabal
Test-Suite test
  type:                exitcode-stdio-1.0
  hs-source-dirs:      test
                       .
  default-language:    Haskell2010
  main-is:             tests.hs
  other-modules:       
  build-depends:       base >=4.14 && <4.15, HUnit
```

`cabal test`

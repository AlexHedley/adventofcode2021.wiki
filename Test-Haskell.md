- [HUnit](https://hackage.haskell.org/package/HUnit)

```haskell
import Test.HUnit
```

```haskell
test1 = TestCase (assertEqual "for (foo 3)," (1,2) (foo 3))
```
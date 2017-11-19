### Functions as lookups
Functions are a generalisation of maps/dictionaries (and even lists of you consider the index to be a key!) and can be seen as "containers" (functors) for values.

### IO as a series of instructions
`IO a` is a recipe to produce values of type `a`, which will be "cooked" only when evaluated via a program's `main :: IO ()`.

### Functors vs. function composition
A function whose type has been applied to another type, i.e. `a -> b -> c` (kind`"* -> *-> *`) becomes `Int -> b -> c` (kind `* -> *`) which means we can write a Functor instance for it, making it mappable - this already exists in GHC.Base on `((->) r)`. For example:
```haskell
> let f = (+2)
> :t f
f :: Num a => a -> a
> let g = fmap (*3) f
> g 5
21
```
That's interesting...
```haskell
> (*3) . (+2) $ 5
21
```
And given that `<$>` is infix for `fmap`...
```haskell
> (*3) `fmap` (+2) $ 5
21
> (*3) <$> (+2) $ 5
21
```

### Swapping params for pointfree
```haskell
f s x = s ++ show x
f s x = (++) s (show x) -- switch to using prefix notation
f = (. show) . (++)     -- reverse calls using a composition section (. firstCall)
```
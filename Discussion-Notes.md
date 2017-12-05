Notes on discussion of chapters covered:

1. All You Need is Lambda
    * Divergence - does this represent an invalid Haskell program?
       - It can be thought of as a "program gone wrong" in the sense that it does not produce a meaningful value. It's used to allow for semantic correctness when dealing with potentiall infinite computations. It is however meaningful in the context of lazy haskell as we sometimes pass around computations over infinite data structures.
    * System FC - the intermediate language that Haskell compiles to, a typed lambda calculus; could this be a portable bytecode of sorts or is it just for optimization? [For further investigation](http://laser.inf.ethz.ch/2012/slides/PeytonJones/Inference%20and%20FC.pdf)
      - This is mostly for optimisation and typechecking. The internal representation of it is known as GHC core. A good talk on GHC's pipeline is here: https://skillsmatter.com/skillscasts/10748-a-look-inside-ghc-s-optimiser. It's free to watch you just need to make an account.
    * When passing in a lambda with a free variable during beta reduction, what does that mean? In Haskell it would be a scope-captured variable, but scopes don't appear to exist in lambda calculus
    * Haxl, a library used by Facebook, was mentioned. [Here's](https://simonmar.github.io/bib/papers/haxl-icfp14.pdf) the original paper and [here's](https://www.youtube.com/watch?v=sT6VJkkhy0o) a recent conference video about it. 
    * The Y-Combinator was discussed as a way to recurse when you don't have a function name to call in the body (since all lambda functions are anonymous) - [For further investigation](https://en.wikipedia.org/wiki/Fixed-point_combinator#Fixed_point_combinators_in_lambda_calculus)
2. Types
    * We don't really understand why:
       ```haskell
       kessel :: (Ord a, Num b) => a -> b -> a ; kessel = undefined
       :t kessel 1 2 -- kessel 1 2 :: forall a. (Num a, Ord a) => a
       ```
       but on GHC 8.2
       ```haskell
       kessel 1 2 :: forall a. (Num a) => a
       ```
3. Misc
    * Why is it `main :: IO ()` rather than `main :: IO Int` since programs return exit codes?
        * Apparently [not all operating systems support this exit code convention](http://code.haskell.org/~dons/haskell-1990-2000/msg01990.html)
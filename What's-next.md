## Recursion schemes
- [Recursion Schemes blog series (5 Parts)](http://blog.sumtypeofway.com/an-introduction-to-recursion-schemes/)
- [Programming with bananas and barbed wire. (Part 1 - not sure if there was a part 2)](https://monad.cat/posts/2016-05-10-barbed-wire.html)
- Further reading
  - [The Expression Problem](https://eli.thegreenplace.net/2016/the-expression-problem-and-its-solutions/)
  - [Data vs. Codata](https://www.tac-tics.net/blog/data-vs-codata)
  - [Bunch of links](https://github.com/passy/awesome-recursion-schemes)

## Monads
### Free Monads
- [Motivation](https://www.tweag.io/posts/2018-02-05-free-monads.html)
- Detail
  - [Why Free Monads Matter](http://www.haskellforall.com/2012/06/you-could-have-invented-free-monads.html)
  - [What does Free buy us?](http://www.parsonsmatt.org/2017/09/22/what_does_free_buy_us.html)
  - [Free Monads Explained](https://medium.com/@olxc/free-monads-explained-pt-1-a5c45fbdac30) - says part 1 but there is no part 2
  - [A more CT view on it](https://blog.functorial.com/posts/2012-07-22-What-Makes-The-Free-Monad-Free.html)
  - [Considered Harmful](https://markkarpov.com/post/free-monad-considered-harmful.html)
- Further reading
  - [A Tour of Some Useful Recursive Types](https://jtobin.io/tour-of-some-recursive-types)
  - [Data types à la carte](http://www.cs.ru.nl/~W.Swierstra/Publications/DataTypesALaCarte.pdf)

### Co-Monads
- https://blog.functorial.com/posts/2016-08-07-Comonads-As-Spaces.html
- [Declarative UIs](https://functorial.com/the-future-is-comonadic/main.pdf) (very short paper)
- cofree

- [free & cofree](http://dlaing.org/cofun/posts/free_and_cofree.html) - Free for DSLs, cofree for interpreters

## Functors
- [co, contra & pro](http://hao.codes/functors.html)
- [profunctors](https://www.schoolofhaskell.com/school/to-infinity-and-beyond/pick-of-the-week/profunctors)
- [24 days contravariant](https://ocharles.org.uk/blog/guest-posts/2013-12-21-24-days-of-hackage-contravariant.html)
- [24 days profunctor](https://ocharles.org.uk/blog/guest-posts/2013-12-22-24-days-of-hackage-profunctors.html)

Fix & MonadFix
- [MonadFix is Time Travel (covers Fix, too)](https://elvishjerricco.github.io/2017/08/22/monadfix-is-time-travel.html)

## Parallelism
- Haskell wiki overviews for [Parallel](https://wiki.haskell.org/Parallel) and [Parallelism](https://wiki.haskell.org/Parallelism) provide a good starting point
### Data Parallelism
- [Data Parallel Haskell](https://wiki.haskell.org/GHC/Data_Parallel_Haskell)
- 5-part [array programming series](https://www.tweag.io/posts/2017-11-16-repa.html) (using Repa) - see links at top for all posts 
- Array processing: [Massiv](https://github.com/lehins/massiv), vs. older [Repa](https://hackage.haskell.org/package/repa)
### Hands-on parallelism
- [Intro](http://www.usrsb.in/laziness-and-parallelism.html) to `parallel` library
- [STM](http://book.realworldhaskell.org/read/software-transactional-memory.html)
- [Video on parallel programming in Haskell](https://www.youtube.com/watch?v=lC5UWG5N8oY)
- [OpenCL](https://lancelet.github.io/posts/2017-12-26-opencl-helloworld.html)
- [Cloud Haskell](https://www.stackbuilders.com/tutorials/haskell/cloud-haskell/)
- [Haxl](https://github.com/facebook/Haxl)
- [Funflow](https://github.com/tweag/funflow)

## Lenses
- [Motivation](http://www.haskellforall.com/2013/05/program-imperatively-using-haskell.html)
- Detail
  - [close look blog](https://mmhaskell.com/blog/2017/6/12/taking-a-close-look-at-lenses)
  - [onboarding](https://medium.com/urbint-engineering/haskell-lens-operator-onboarding-a235481e8fac)
- Further reading
  - [more theory](https://blog.jle.im/entry/lenses-products-prisms-sums.html)
  - [lens over tea](https://artyom.me/lens-over-tea-1) - more in-depth

## FRP
- [reflex with brick](http://hexagoxel.de/postsforpublish/posts/2017-10-30-brick-plus-reflex.html) to avoid ghcjs

## Pipes/Streaming
- [discussion](https://www.reddit.com/r/haskell/comments/5x2g0r/streaming_package_vs_pipes_conduit_question_on/)
- https://hackage.haskell.org/package/foldl-1.2.3/docs/Control-Foldl.html
- https://hackage.haskell.org/package/streamly
- https://www.reddit.com/r/haskell/comments/85jgm5/say_hello_to_haskell_streaming_performance/
- https://hackage.haskell.org/package/streamly-0.1.1/docs/Streamly-Tutorial.html

## Tagless final style
- http://okmij.org/ftp/tagless-final/

## Monoids
- http://eed3si9n.com/herding-cats/Free-monoids.html
- [Looong detailed post](https://bartoszmilewski.com/2017/02/09/monoids-on-steroids/)
- [Free Monoidal Functors](https://bartoszmilewski.com/2018/02/17/free-monoidal-functors/)
- [Beautiful Aggregations](http://tech.frontrowed.com/2017/09/22/aggregations/)

## Arrows
- some skepticism about their use
- lots of overlap with monads & applicatives
- [arrow extension](https://ocharles.org.uk/blog/guest-posts/2014-12-21-arrows.html)
- [Understanding](https://en.wikibooks.org/wiki/Haskell/Understanding_arrows) looks thorough & has diagrams

## Linear types
- [Motivation](https://m0ar.github.io/safe-streaming/2017/06/19/linear-types-101.html)
- [Detail](https://www.tweag.io/posts/2017-03-13-linear-types.html)
- Further reading
  - https://arxiv.org/pdf/1710.09756.pdf
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/haskell-linear-submitted.pdf

## Denotational semantics

- [Follow the denotation](http://reasonablypolymorphic.com/blog/follow-the-denotation/)

## Group project
- [bombastic-hs](http://github.com/ahri/bombastic-hs) only has basic logic, plenty of work to do
  - refactoring
    - typeclass application
    - DSL with StateT
  - UI
    - CLI
    - Web
  - AI
  - Networking (client/server [WebSockets], p2p [WebRTC])
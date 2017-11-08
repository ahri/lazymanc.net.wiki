Functions are a generalisation of maps/dictionaries (and even lists of you consider the index to be a key!) and can be seen as "containers" (functors) for values.

"IO a" is a recipe to produce values of type "a", which will be "cooked" only when evaluated via a program's "main :: IO ()".
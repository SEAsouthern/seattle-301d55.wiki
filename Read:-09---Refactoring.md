Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data — Wikipedia

Pure Function has two requirements:
* It returns the same result if given the same arguments (it is also referred as deterministic)
* It does not cause any observable side effects

Need to make sure all values are passed on as parameters of a function. No external objects. 

If a function reads external files it can't be a pure function. The file's contents can change. 

Any function that relies on a random number generator cannot be a pure function. 

Any function that modifies a global object can't be pure. Doesn't pass the 'does not cause any observable side effects' test. 

Pure function benefits:
-Easier to test

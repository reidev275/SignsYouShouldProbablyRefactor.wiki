A list of signs that you should probably refactor.  This list is in no particular order and is designed to be somewhat controversial.  Are there times when breaking one of these is warranted?  Sure, that's why the title is "Signs you should **probably** refactor".  This list is simply codification of thoughts that go through my head as I develop and refactor code.

1. [You have a method that accepts more than 2 parameters](https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-have-a-method-that-accepts-more-than-2-parameters)
2.	[You have public methods not implementing an interface]
(https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-have-public-methods-not-implementing-an-interface)
3.	[You are using inheritance]
(https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-are-using-inheritance)
4.	[You are only using a portion of an argument's members]
(https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-are-only-using-a-portion-of-an-argument's-members)
5.	[You don't have null checks as the beginning of a public method]
(https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-don't-have-null-checks-as-the-beginning-of-a-public-method)
6.	[You have a switch statement]
(https://github.com/reidev275/SignsYouShouldProbablyRefactor/wiki/You-have-a-switch-statement)
7.	You are using the else keyword
8.	You have an enum
9.	You have a method with more than 5 lines of code
10.	You have a class with more than 50 lines of code
11.	You are calling a member of a member (i.e.  myObject.Property.ChildProperty)
12.	You have a class that has to implement IDisposable
13.     You are using the "new" keyword
14.     You have abbreviated variable names
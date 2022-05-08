Welcome to the MarsRoverKata wiki!

Here are notes took during the development either from the tutorial

Recall, the commands used till now (The installed SDK is .NET 6)

dotnet new sln MarsRover

dotnet new console -n MarsRover

dotnet new xunit -n MarsRover.Tests

dotnet add MarsRover.Tests package FluentAsserions

[The project.csproj]    [Finds the last stable version]

dotnet sln add (ls -r **/*.csproj)

dotnet new gitignore

git init

git add *

git remote add origin https://blabla.git


---
### Arrange, Act, Assert

1. Can be mapped to Given-When-Then.
2. GWT is a part of BDD (Behavior-Driven Development)
3. GWT is used in Gherkin language, which is a part of Cucumber framework
4. [FromVideo] Gherkin is a language to write acceptance criteria for user story. It makes it easy to translate the acceptance criteria into your test.

---
### [7:05]

The test is now green and completed the second phase of TDD cycle which is make it Green==Pass.

The third phase of TDD is: *Refactoring*

by any mean

---
### Trangulation in TDD \[7:35]

Previously, we provided the minimum possible implementation to the test to pass.

But this works only for one position: the starting one. What about different positions?

We need to make another test for different positions.

Different combinations of same result or way is called **Trangulation** in TDD.

**Triangulation** Technique in Depth


The main goal of triangulation is to prove that the code is not general enough along some axis (class of tests) by writing a test and then making sure it passes. Effective application of the technique requires to prove and eliminate all such “weirdnesses” or non-generalities from the production code after each Red-Green-Refactor cycle for business requirements. This is, in fact, the 3rd cycle of Test-Driven-Development called Mini Cycle of TDD, it should be executed about every 10 minutes.

More in https://www.tddfellow.com/blog/2016/08/31/getting-stuck-while-doing-tdd-part-3-triangulation-to-the-rescue/

---
Remeber, we make minimum change in the code to make the test pass.

**Fact** *Vs* **Theory**

Theory tests are parameterized and can take outside input. Fact tests, however, are not parameterized and cannot take outside input.

So far, **Empty Command Feature** is now implemented with no further tringulation to return the right value.

---
### Feature 2: Move Forward [9:16]

\[8:30] recall, we make a hardcoded right solution to pass the test and then make **triangulation**

A simple way to triangulate is to make parameterized test.

---
### [13:55]

Switch case in Object-Oriented is a code smell. It means that your code lacks polymorphism.

It's an object-oriented abuser.

Further read in https://refactoring.guru/smells/switch-statements

As mentioned in the link, the switch statements code smell is solved by the strategies

1. Replace Type code with subclasses, or
2. Replace Type code with State/Strategy, *which we will use in our course*


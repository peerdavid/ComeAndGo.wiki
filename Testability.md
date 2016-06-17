# Table of Contents
1. [General](#general)
2. [How to write Unit-Tests](#how-to-write-unit-tests)


## General
We write unit tests in our business layer, and only in our business layer:
We won't test our presentation layer, because it's very time consuming.
Our infrastructure layer is nothing else, than a wrapper to external resources. If there
is logic, which should be tested, the code is written in the wrong layer.

## How to write Unit-Tests
1. At first, write the test and not the code
2. Run the test => the test should be red (because no code exists -> this step is very important to ensure, that the test fails if the code is invalid)
3. Write the code
4. Now, the test should be green

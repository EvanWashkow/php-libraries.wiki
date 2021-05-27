## Introduction

PHP libraries was created to allow rapid, scalable development in PHP. It adds object-oriented libraries similar to Java and C#.

In this wiki, I do my best to highlight certain main features as well cover the more complex areas of the various libraries. However, maintaining an exhaustive list of every feature as well as subsequent updates is unrealistic, and will not happen. Rather, my premise is that you are a competent developer, and that you are able to read code yourself. I strive to write clear, meaningful code that explains itself at first glance without any documentation.  Even so, the code is well-documented, furthering its readability.


## Directories

Yes, I have two source directories. Kill me now. I was too eager (and probably arrogant) when I created the first one: `PHP\Libraries`. I have realized this mistake and am going to be iteratively migrating source to the new namespace `EvanWashkow\PHPLibraries`.
* `src`: `EvanWashkow\Libraries` source
* `src-php`: `PHP\Libraries` source
* `tests`: `EvanWashkow\Libraries\Tests` namespace containing tests for the corresponding source
* `tests-php`: `PHP\Libraries\Tests` namespace containing tests for the corresponding source


## Coding Practices

1. Strict typing
    1. Function parameters: always specify the parameter type expected, where at all possible.
        1. Prevents the system from reaching an invalid state
        2. More secure: prevents corrupted / malicious data from being injected into variables.
    2. Return values: do not return `null`, return a strict type where at all possible.
        1. `null` introduces mixed types that pop up at random, introducing lurking, hard-to-track bugs since there is not a single point of failure.
        2. Handling `null` is the same as handling Exceptions, but with less information as to what went wrong.
2. Test Driven Development: Everything should be written following the TDD workflow.
## Challenges

-   PHP does not enforce a clear path of execution, allowing PHP code to be mixed with HTML/display elements.
-   In order to solve this, a clear pipeline/path of execution needed to be established.
-   None of the existing frameworks provided a solution for re-use of the same logic for multiple input and output types.
-   Upon receiving a request, a generic framework would have to first figure out the input type it received in a intelligent manner and then use the correct input decoder based on the actual input type.
-   In the case of a Flash client, using Flash-remoting to communicate, this would be a specific Remote Call; a request from a webbrowser could in essence be considered to be the same request, but with added visual rendering.
-   A uniform way of specifying a request needed to be specified.
-   A uniform way was needed to describe sets of shared logic used in different sets.
    -   I.e. /showreservations and /makereservation could both require user authentication.
-   Any input type dependent logic had to dynamically be executed based on the initial inspection of the request.
-   Because of that, the underlying design of Colore was inspired/based on the principles of Digital Signal Processors.

## Solution

Because remote calls from a client could clearly be mapped out to a chain of logic, Colore was therefor centered around the concept of providing a solution to mapping out and executing these individual chains of logic.

Colore does so by implementing a Master-Worker pattern and makes use of the following patterns and concepts:

-   [Aspect-Oriented Programming](http://en.wikipedia.org/wiki/Aspect-oriented_programming)
-   [Chain-of-Responsibility pattern](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern)
-   [Dependency Injection](http://en.wikipedia.org/wiki/Dependency_injection)
-   [Flow-based Programming](http://en.wikipedia.org/wiki/Flow-based_programming)
-   [Inversion of Control](http://en.wikipedia.org/wiki/Inversion_of_control)
-   [Separation of Concern](http://en.wikipedia.org/wiki/Separation_of_concern)

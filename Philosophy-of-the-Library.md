This library aims to provide users with a simple and modular framework that allows them to experiment with the Job Shop Scheduling Problem easily. On this page, I will introduce briefly the software engineering principles followed to achieve this. Of course, these principles are not mine, but I have learned them from various resources. A side note is that what I am writing here is my interpretation of them. Thus, I recommend the reader to take this advice with a grain of salt and go to the sources in case of doubt. Hopefully, this can be of help to any programmer who is looking to improve their coding skills.

## Clean Code
A book that has highly influenced the design of this library is _Clean Code_, by Robert Cecil Martin. Almost every idea introduced by this author has been tried to be implemented as closely as possible, including the ideas from his previous book.

## SOLID Principles
* **Single-responsibility:** Each function or class should do one and only one thing. Some corollaries follow from this statement. First, functions and methods should be small. A method with more than 20 lines of code is probably doing too many things and we should extract this extra functionality into new methods. Maybe, the only exception to this rule is when that extra thing can be easily done in just one or two lines of code.

* **Open-close:**

* **Liskov substitution:**

* **Interface segregation:**

* **Dependency inversion:**
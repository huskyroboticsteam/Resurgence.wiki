In order to help with documenting our source code, we have set up Doxygen for the project. When anything gets pushed or merged to `master`, the CI will automatically generate documentation and will publish it at [https://huskyroboticsteam.github.io/PY2020](https://huskyroboticsteam.github.io/PY2020). You shouldn't need to actually install anything on your computer unless you want to generate a local copy of the documentation. Note: please **do not** check any generated documentation into Git! (`.gitignore` should take care of this for the most part.)

This is a quick reference on how to use Doxygen to document our source code. More details can be found in the [Doxygen manual.](https://www.doxygen.nl/manual/index.html)

## Basic Code Documentation
### Doc Comments
Doxygen uses a syntax that is somewhat similar to Javadoc. To create a documentation comment which will be parsed by Doxygen, use the following syntax:
```
/**
  comment text here
*/
```
Doc comments are considered to be documenting the code that is directly below them. 

Preferably, doc comments should be in the header files; code that is in `.cpp` files should be considered private implementations. Please document things that only exist inside the `.cpp` files if it will help others understand the implementation later, but this documentation will not be picked up by Doxygen. It is also unnecessary to add doc comments in the `.cpp` file for things declared and documented in the header file.

### Method Comments

To document a method, add a doc comment above the method describing what it does. You should use the following special commands where appropriate:
* `@param '['dir']' <parameter-name> { parameter description }` ([Doxygen Manual](https://www.doxygen.nl/manual/commands.html#cmdparam)) - documents a method parameter. The `dir` can be `in`, `out`, or `in,out`, specifying the direction of the parameter (e.g. for output parameters you should use `out`). Most parameters will likely be `in` so the direction is optional; please make sure to specify it for an output parameter though.
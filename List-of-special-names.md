Adv tries as hard as possible to minimize the amount of hard-coded features to allow libraries to come up with their own. Unfortunately, it doesn't get rid of them completely. This page documents all hard-coded names which have special meaning to the interpreter.

# Classes
## Built-in classes
These are embedded into the interpreter and are always loaded.
- `Object` - No special behaviour
- `Null` - Is the default value of fields and a few other things

## Special classes
These are implemented by adv libraries, but have special meaning for the interpreter. If any of these is not defined, `Null` will be used instead.
- `True` - Is returned by `is` and `=` expressions; Triggers `if` and `while` statements
- `False` - Is returned by `is` and `=` expressions

## Characters
All classes whose name consists of one character wrapped in single quotes will be treated as chars by built-in methods.

# Methods
## Built-in methods
These are implemented by adv libraries, but have special meaning for the interpreter. If they're called on the entry point object and their body is empty, they will have special behaviour.

- `'builtin:push_char'` - Pushes a char to the char stack
- `'builtin:pop_char'` - Pops a char from the char stack
- `'builtin:write'` - Writes the contents of the char stack to stdio, then clears it
- `'builtin:read'` - Clears the char stack, then reads line from stdio and pushes it

## Main method
- `main` - The method that's called on the entry point object 
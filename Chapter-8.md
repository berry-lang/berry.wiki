# 7. Advanced features

## 7.1 `strict` mode

Berry allows full freedom from the developer. But after some experience in coding with Berry, you will find that there are common mistakes that are hard to find and that the compiler could help you catch. The `strict` mode does additional checks **at compile time** about some common mistakes.

This mode is enabled with `import strict` or when running Berry with `-s` option: `berry -s`

### Mandatory `var` for local variables

This is the most common mistake, a variable assigned without `var` is either global if a global already exists or local otherwise. Strict mode rejects the assignment if there is no global with the same name.

No more allowed:

```
def f()
  i = 0    # this is a local variable
  var j = 0
end
syntax_error: stdin:2: strict: no global 'i', did you mean 'var i'?
```

But still works for globals:

```
g_i = 0
def f()
  g_i = 1
end
```

### No overriding of builtins

Berry allows to override a builtin. This is however generally not desirable and a source of hard to find bugs.

```
map = 1
syntax_error: stdin:1: strict: redefinition of builtin 'map'
```

### Multiple `var` with same name not allowed in same scope

Berry tolerated multiple declaration of a local variable with the same name. This is now considered as an error (even without strict mode).

```
def f()
  var a
  var a   # redefinition of a
end
syntax_error: stdin:3: redefinition of 'a'
```

### No hiding of local variable from outer scope

In Berry you can declare local variables with the same name in inner scope. The variable in the inner scope hides the variable from outer scope for the duration of the scope.

The only exception is that variables starting with dot '.' can mask from outer scope. This is the case with hidden local variable `.it` when multiple `for` are embedded.

```
def f()
  var a    # variable in outer scope
  if a
    var a  # redefinition of a in inner scope
  end
end
syntax_error: stdin:4: strict: redefinition of 'a' from outer scope
```

## 7.2 Virtual members

## 7.3 How-to package a module

## 7.4 Solidification




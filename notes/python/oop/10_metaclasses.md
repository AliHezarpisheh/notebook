# Metaclasses

1. We create objects from classes by instantiating a class. Instantiating a class is
   done by calling the class: `()`.
2. A class is another object with two very limited jobs: it has the special methods used
   to create and manage instances of the class, and it also acts as a container for the
   method definitions for objects of the class. We create class objects by using `class`
   keyword.
3. The `type` class is the internal object that builds our application classes. When we
   enter the code for a class, the details of the construction are actually the
   responsibility of methods of the `type` class.

**The `type` object is called metaclass, the class used to build classes.** Most of the
time, we're perfectly happy with letting a `class` statement be handled by the `type`
metaclass so our application code can run. There's one place, however, where we might
want to change how `type` works.

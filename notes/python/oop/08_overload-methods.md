# Overload Methods

Sometimes, one method of our class methods have two or more separate definition. In this
case, we use `|` operator to set a union type hint for the parameters and the logic
should be handled inside the method.

For clearing things to `mypy`, we need to provide the overloaded definition. This is
done with a special decoration from the `typing` module, `@overload`. We should provide
two method definitions with the two alternatives; after these, we'll provide the real
method definition that does the useful work. The overloaded definitions are not
mandatory.

```py
BaseMapping = abc.Mapping[Comparable, Any]


class Lookup(BaseMapping):
    @overload
    def __init__(
        self,
        source: Iterable[tuple[Comparable, Any]]
    ) -> None: ...

    @overload
    def __init__(self, source: BaseMapping) -> None: ...

    def __init__(
        source: Union[
            Iterable[
                tuple[Comparable, Any]
            ],
            BaseMapping,
            None
        ] = None,
    ) -> None:
        sorted_pairs: Sequence[tuple[Comparable, Any]]
        if isinstance(source, Sequence):
            sorted_pairs = sorted(source)
        elif isinstance(source, abc.Mapping):
            sorted_pairs = sorted(source.items())
        else:
            sorted_pairs = []
            self.key_list = [p[0] for p in sorted_pairs]
            self.value_list = [p[1] for p in sorted_pairs]
```

That's it! This was a short chapter, right =)?

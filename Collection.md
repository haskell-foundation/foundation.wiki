Collection
==========

All elements that can contains 0 to many values are `Collection`. You can at least perform the following operation on a collection:

* `null`: to test if the `Collection` is empty or not;
* `length`: to tell you how much element you have in the `Collection`.

Sequential
==========

`Sequential`is a `Collection` which also have the following property:

> all elements that can sequentially consumed/processed are `Sequential`.

Typical sequential operations are: `take`, `drop`, `splitAt`, `break` and `span`.
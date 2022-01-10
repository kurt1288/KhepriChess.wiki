Here's what I would like to do, at some point. Of course, this list isn't in any particular order and things on this list might never be done.

- [ ] remove triangular pv-table (in favor of using the transposition tables)
- [ ] add mobility to evaluation
- [ ] add some king safety evaluation (at least pawn shield)
- [ ] add some sort of tempo evaluation
- [ ] consider changing negamax to fail-soft
- [ ] look into changing bishop and rook attacks arrays so that the magic index bigint doesn't have to be casted to a Number
- [ ] add automated tests to run multiple perft tests
- [ ] Use native popcount, if it's ever implemented (https://github.com/tc39/proposal-bigint-math)
- [x] generated moves are currently stored in an array inside an object. could be converted to just an array.
- [x] hash table probing in q-search?
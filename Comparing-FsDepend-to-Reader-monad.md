Most of the functionality that FsDepend brings can also be achieved using the Reader monad.
In the Samples folder there is a parallel implementation using Reader Monad for examples `Reservations1` thru `Reservations5` except for `Reservations4` which is not possible with Reader Monad.

In the ReadMe I make some claims, lets compare them:

Claim | FsDepend | Reader monad | Explanation
-------|--|--|--
Simple and explicit injection definitions with defaults | yes | no  | With Reader Monad defaults are not possible, injection is always full
Fast: functions are fully resolved and ready to be used | yes | yes | This is because of the applicative style of `let! ... let! ... return fun p1 -> ...` which is required with FsDepend, but can also be used with Reader monad.
Selective, multilevel, partial and localized code injection  | yes | partial | With Reader Monad multilevel injection is not possible
Capacity to print out injectable entries | yes | no | With Reader Monad this is not possible
A natural way to coding progression with reduced refactoring | yes | maybe | This is a very subjective and fuzzy claim.



Differences
-----------

There are some basic differences.
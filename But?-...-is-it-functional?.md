# Is Dependency Injection functional?

The example that I am using comes from Mark Seeman's blog entries:
https://blog.ploeh.dk/2017/01/30/partial-application-is-dependency-injection/
https://blog.ploeh.dk/2017/02/02/dependency-rejection/

He concludes that DI is not functional, because when you inject 
an impure function into a pure function it becomes impure, which is correct.

Every program has a set of pure and impure functions and the trick is to program them in a way that there
is a clear separation between them. You want most of your logic to reside in the pure functions and the impure functions
to handle the interaction with the outside world and to have an intermediate layer that allows both pure and impure functions to interact.

In the second part of the blog: https://blog.ploeh.dk/2017/02/02/dependency-rejection/
Seeman provides a pure version of `tryAccept` that has no dependencies:

    let tryAcceptPure capacity reservations reservation =
        let reservedSeats = reservations |> List.sumBy (fun x -> x.Quantity)
        if reservedSeats + reservation.Quantity <= capacity
        then { reservation with IsAccepted = true } |> Some
        else None

and then that intermediate layer that communicates pure with impure:

    let tryAcceptComposition reservation =
        reservation.Date
        |> DB.readReservations connectionString
        |> flip (tryAccept 10) reservation
        |> Option.map (DB.createReservation connectionString)

Using FsDepend this would translate to this:

    let tryAcceptD = Depend.depend {
        let! capacity           = capacityD
        let! readReservations
           , createReservation  = dbFunctionsD
        return
            fun reservation ->
                readReservations reservation.Date
                |> swap (tryAcceptPure capacity) reservation
                |> Option.map createReservation
    }

So dependency injection should be used mostly for the impure functions and/or for that layer between pure and impure. 
It can also be used with pure functions as long you only inject immutable values or other pure functions
and never potentially impure functions.

When `tryAcceptPure` is separated like in this case it also allows you to inject the function itself making the logic swappable:

    let tryAcceptPureD = Depend.depend3 <@ tryAcceptPure @>

    let tryAcceptD = Depend.depend {
        let! capacity           = capacityD
        let! readReservations
           , createReservation  = dbFunctionsD
        let! tryAcceptPure      = tryAcceptPureD
        return
            fun reservation ->
                readReservations reservation.Date
                |> swap (tryAcceptPure capacity) reservation
                |> Option.map createReservation
    }




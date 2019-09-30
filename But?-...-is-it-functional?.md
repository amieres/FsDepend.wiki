# Is Dependency Injection functional?

The example that I am using comes from Mark Seeman's blog entries:
https://blog.ploeh.dk/2017/01/30/partial-application-is-dependency-injection/
https://blog.ploeh.dk/2017/02/02/dependency-rejection/

He concludes that DI is not functional, because when you inject 
an impure function into a pure function it becomes impure, which is correct. Then again, it depends on whether the injected functions are impure or not.

Every program has a set of pure and impure functions and the trick is to program them in a way that there
is a clear separation between them. You want most of your logic to reside in the pure functions and the impure functions
to handle the interaction with the outside world and to have an intermediate (impure) layer that allows both pure and impure functions to interact.

For instance, in the second part of the series: https://blog.ploeh.dk/2017/02/02/dependency-rejection/
Seeman provides a pure version of `tryAccept` that has no dependencies at all:

    let tryAcceptPure capacity reservations reservation =
        let reservedSeats = reservations |> List.sumBy (fun x -> x.Quantity)
        if reservedSeats + reservation.Quantity <= capacity
        then { reservation with IsAccepted = true } |> Some
        else None

and then shows the intermediate layer that communicates pure with impure:

    let tryAcceptComposition reservation =
        reservation.Date
        |> DB.readReservations connectionString
        |> flip (tryAccept 10) reservation
        |> Option.map (DB.createReservation connectionString)

Using FsDepend this intermediate layer translates to this:

    let tryAcceptD = Depend.depend {
        let! capacity           = capacityD
        let! readReservations
           , createReservation  = dbFunctionsD
        return
            fun reservation ->
                readReservations reservation.Date
                |> flip (tryAcceptPure capacity) reservation
                |> Option.map createReservation
    }

Here we have that clear separation between pure, impure and intermediate. 
`tryAcceptPure` is pure, the DB functions are impure 
and `tryAccceptD` and the other 'D' values form the intermediate layer.

Dependency injection should be used mostly for that layer between pure and impure. 
It can also be used with pure functions as long as you only inject immutable values or other pure functions
and never impure functions.

When `tryAcceptPure` is separated like in this case it also allows you to inject the function itself making the main logic swappable:

    let tryAcceptPureD = Depend.depend3 <@ tryAcceptPure @>

    let tryAcceptD = Depend.depend {
        let! capacity           = capacityD
        let! readReservations
           , createReservation  = dbFunctionsD
        let! tryAcceptPure      = tryAcceptPureD
        return
            fun reservation ->
                readReservations reservation.Date
                |> flip (tryAcceptPure capacity) reservation
                |> Option.map createReservation
    }




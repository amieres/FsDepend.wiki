# FsDepend
Functional Dependency Injection for FSharp

This module provides a novel approach to dependency injection in F#.

## Getting started

Simply copy the code in Depend.fs into your project.

Define injectable entries like this:

    let connectionStringD   = Depend.depend0 <@ Globals.connectionString  @>
    let capacityD           = Depend.depend0 <@ Globals.capacity          @>
    let readReservationsD   = Depend.depend2 <@ DB.readReservations       @>
    let createReservationD  = Depend.depend2 <@ DB.createReservation      @>

Match the number of parameters in your function with the last digit in `Depend.depend#`.

Reference them in your functions like this, (from version 5.0 of F# `let! .. !and` will be available and preferable) :

    let myFunctionD = Depend.depend {
        let! connectionString   = connectionStringD
        let! capacity           = capacityD
        let! readReservations   = readReservationsD
        let! createReservation  = createReservationD

return your function like this:

        return 
            fun param1 param2 -> 
                 if readReservations connectionString param1 < capacity 
                 then Some(createReservation param2) 
                 else None
    }

Inject the required code like this:

    let myFunction = 
        myFunctionD 
        |> Depend.resolver 
            [   Depend.replace0 <@ Globals.capacity    @> 50 
                Depend.replace2 <@ DB.readReservations @> readReservationsMock ]

This step needs to be done only once with the main function, not for each function.

Invoke your function as you would normally, like this:

    myFunction p1 p2

## Usage Example
The best way to explain how it works is with examples. 
Code examples taken from this excellent blog:
https://blog.ploeh.dk/2017/01/30/partial-application-is-dependency-injection/

Since this is going to be an evolving example, we start with some common code required going forward:

    module CommonDefs =
        open System

        type Reservation = {
            Date        : DateTimeOffset
            Quantity    : int
            IsAccepted  : bool
        }

        module Globals =
            let capacity         = 100
            let connectionString = "some connection string"

        module DB =
            // string -> DateTimeOffset -> Reservation list
            let readReservations (connectionString:string) (date:DateTimeOffset) : Reservation list = failwith "Not Implemented"
            // string -> Reservation -> int
            let createReservation (connectionString:string) (reservation:Reservation) : int = failwith "Not implemented"

The example deals with the creation of a reservation system, and so we have a `Reservation` type, some global values that represent the context, like connection string and capacity, and a pair of external functions that connect to a database to retrieve and store reservations. These are going to be the dependencies.

### First version: Everything hardcoded.

The example revolves around a function called `tryAccept` :

    module Example =
        open System
        open CommonDefs

        // Reservation -> int option
        let tryAccept0 reservation : int option =
            let reservedSeats =
                DB.readReservations Globals.connectionString reservation.Date |> List.sumBy (fun x -> x.Quantity)
            if reservedSeats + reservation.Quantity <= Globals.capacity
            then DB.createReservation Globals.connectionString { reservation with IsAccepted = true } |> Some
            else None

The first version `tryAccept0` does not use any dependency injection, it simply references directly the elements it needs. In that sense the functionality is fully 'Hard Coded'. Testing can only be done by using the same hard-coded context.

This is how programming any piece of code normally starts. 
You try to make the code work for a specific case you are trying to solve.
Later on you make the code more generic and testable by, among other things...

## Second version: adding Dependency Injection

So you add Dependency Injection:

    let connectionStringD   = Depend.depend0 <@ Globals.connectionString  @>
    let capacityD           = Depend.depend0 <@ Globals.capacity          @>
    let readReservationsD   = Depend.depend2 <@ DB.readReservations       @>
    let createReservationD  = Depend.depend2 <@ DB.createReservation      @>

    // Depend<(Reservation -> int option)>
    let tryAcceptD = Depend.depend {
        let! connectionString   = connectionStringD
        let! capacity           = capacityD
        let! readReservations   = readReservationsD
        let! createReservation  = createReservationD

        return
            fun reservation ->
                let reservedSeats =
                    readReservations connectionString reservation.Date |> List.sumBy (fun x -> x.Quantity)
                if reservedSeats + reservation.Quantity <= capacity
                then createReservation connectionString { reservation with IsAccepted = true } |> Some
                else None
    }

    // Reservation -> int option
    let tryAccept = tryAcceptD |> Depend.resolver []

This example demonstrates how to define and reference the dependencies.

### Define dependencies

The line

    let readReservationsD   = Depend.depend2 <@ DB.readReservations  @>` 
    
provides a definition for a replaceable 
element that uses by default the current definition of `DB.readReservations`. The last digit of `Depend.depend2` indicates 
the number of parameters the function takes, `depend0` means it is not a function but a value, `depend1` a function with one parameter, 
`depend2` takes 2, and so on, up to 5. The Quotation Expression is used as a way to obtain the name of the function to be replaced.

The capital `D` at the end is used to indicate that it is a `Depend` monad: 

- `readReservations` is of type: `string -> DateTimeOffset -> Reservation list`
- `readReservationsD` is of type: `Depend<(string -> DateTimeOffset -> Reservation list)>`

### Reference/Retrieve

To facilitate the use of dependencies there is a Computation Expression: **`...= Depend.depend {`**. The first section of `tryAcceptD` retrieves the actual dependent values using `let!` syntax:

    let! readReservations   = readReservationsD

### Return lambda function

After retrieving all the dependencies we immediately return the function as a lambda with **`return fun reservation ->`**. In this version of the example the returned lambda function is exactly like the original `tryAccept0` 
except that it uses the retrieved values instead of the global ones (`readReservations` instead of  `DB.readReservations`).

**IMPORTANT:** Always separate your Depend CE in these 2 parts. Do not intermingle `let!` within your actual function.

Notice that the input parameter to `tryAccept` (in this case `reservation`) go in the lambda function not `tryAcceptD`.
That is, instead of putting `resevation` here:

    let tryAcceptD reservation = Depend.depend {...
    
the parameter goes here:

    return fun reservation -> ...


### Selective Injection

Finally, the line:

    let tryAccept = tryAcceptD |> Depend.resolver []
    
returns a version of tryAccept that uses the default values for all dependencies. 
The input list are for the dependencies to be injected, when it is empty the default values are used.

This way we can selectively replace dependencies, for instance:

    let readReservationsMock connStr date =  ... 

    let tryAccept = // Reservation -> int option
        tryAcceptD 
        |> Depend.resolver 
            [   Depend.replace0 <@ Globals.capacity    @> 50 
                Depend.replace2 <@ DB.readReservations @> readReservationsMock ]

## Multilevel Injection

In the present example, the function `tryAccept` does not really
need to be aware of `connectionString` as that is a concern of `readReservations` and 
`createReservation`. To reflect that, we can bake `connectionString` into the `DB.` functions in an intermediate step, like this:

    let dbFunctionsD = Depend.depend {
        let! connectionString  = connectionStringD
        let! readReservations  = readReservationsD
        let! createReservation = createReservationD

        return (readReservations  connectionString)
              ,(createReservation connectionString)
    }

And refactor `tryAcceptD` this way:

    let tryAcceptD = Depend.depend {
        let! capacity           = capacityD
        let! readReservations
           , createReservation  = dbFunctionsD

        return
            fun reservation ->
                let reservedSeats =
                    readReservations reservation.Date |> List.sumBy (fun x -> x.Quantity)
                if reservedSeats + reservation.Quantity <= capacity
                then createReservation { reservation with IsAccepted = true } |> Some
                else None
    }

Note: In `dbFunctionsD` instead of a tuple, an anonymous record can also be used to return `readReservations` and 
`createReservation` together.

### Printing the dependency list

    tryAcceptD |> Depend.toString |> printfn "%s"

produces the following output:

    FSI_0002+CommonDefs+DB.createReservation           <fun:getName2@382>
    FSI_0002+CommonDefs+DB.readReservations            <fun:getName2@382>
    FSI_0002+CommonDefs+Globals.capacity               100
    FSI_0002+CommonDefs+Globals.connectionString       "some connection string"
    NoMore <fun:tryAcceptD@1241-4>

One interesting thing to notice here is that even though `tryAcceptD` has `dbFunctionsD` as a dependency this one does not show in the list. Instead its dependents show. That means that as defined, `dbFunctionsD` cannot itself be injected.

If we wanted to inject it then we could add the following:

    let dbFunctionsDD = Depend.depend0 <@ dbFunctionsD @>

    let tryAcceptD = Depend.depend {
        let! capacity             = capacityD
        let! dbFunctionsD         = dbFunctionsDD
        let! readReservations2
           , createReservation2   = dbFunctionsD
        return
        ...
           
by defining `dbFunctionsDD` (with double 'D') as a dependency of a dependency (using `Depend.depend0`) it allows 
us to also replace `dbFunctionsD`. Now when we print the dependencies it shows:

    FSI_0004+CommonDefs+DB.createReservation           <fun:getName2@1776-1>
    FSI_0004+CommonDefs+DB.readReservations            <fun:getName2@1776-1>
    FSI_0004+CommonDefs+Globals.capacity               100
    FSI_0004+CommonDefs+Globals.connectionString       "some connection string"
    FSI_0004+Example.dbFunctionsD         Dependency
      (Some
         ("FSI_0004+CommonDefs+Globals.connectionString", "some connection string"),
       <fun:bindR@1813-9>)
    NoMore <fun:tryAcceptD@2779-6>

## Generic functions

Generic functions cannot be used directly, for instance, the following code causes an error:

    let log  fmt = Printf.ksprintf (printfn "%s") fmt
    let logD ()  = Depend.depend1 <@ log @>   
    
    let tryAcceptD = Depend.depend {
        let! log = logD() // use a function to avoid Generic Value error
        ...
        return
            fun reservation ->
                log "Capacity: %d" capacity                     // First use fixes a type for log
                log "Connection String %s" connectionString     // ERROR two different types for log
                ...

The function `log` outside of `tryAcceptD` is generic, but the instantiation in `tryAcceptD` cannot be generic.
To solve this issue we can use an interface instead of a function, like this:

    let   log fmt = Printf.ksprintf (printfn "%s") fmt
    type ILogger  = abstract Log : Printf.StringFormat<'a,unit> -> 'a
    let   logger  = { new ILogger with member __.Log fmt = log fmt }
    let   loggerD = Depend.depend0 <@ logger @>

    let tryAcceptD = Depend.depend {
        let! logger = loggerD
        ...
        return
            fun reservation ->
                logger.Log "Capacity: %d" capacity
                logger.Log "Connection String %s" connectionString  // no problem
                ...

The `logger` object of type `ILogger` can have a generic member `Log` which can be used with different types in `tryAccept`.

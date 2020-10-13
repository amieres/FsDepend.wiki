Most of the functionality that **FsDepend** brings can also be achieved using the **Reader** monad.
In the Samples folder there is a parallel implementation using **Reader** Monad for examples `Reservations1` thru `Reservations5` except for `Reservations4` which is not possible with **Reader** Monad.

In the ReadMe I make some claims, lets compare them:

Claim | **FsDepend** | **Reader** monad | Explanation
-------|--|--|--
Simple and explicit injection definitions with defaults | yes | no  | With **Reader** Monad defaults are not possible, injection is always full
Fast: functions are fully resolved and ready to be used | yes | yes | This is because of the applicative style of `let! ... let! ... return fun p1 -> ...` which is required with **FsDepend**, but can also be used with **Reader** monad.
Selective, multilevel, partial and localized code injection  | yes | partial | With **Reader** Monad multilevel injection is not possible
Capacity to print out injectable entries | yes | no | With **Reader** Monad this is not possible
A natural way to coding progression with reduced refactoring | yes | ---| Typically during development, dependency injection is added later in the process. With **FsDepend** is easy to keep current implementations as defaults that can be nevertheless be injected/replaced with other definitions.

# Differences between **FsDepend** and **Reader** Monad

## Declaring dependencies - **Reader** Applicative

There are some basic differences in how **Reader** monads are used.
Although the use of `interface` is not strictly required as seen in example `ReaderComparison\Reservations1 - Simple Injection.fsx` 
the result is too rigid to be practical, because it ties every function that uses the monad to an object that must implement all possible functionality whether it is used or not.

Instead, the recommended way is using interfaces like demonstrated in `ReaderComparison\Reservation1a - Interface Injection.fsx` 
which allows more flexibility because the injected object only needs to implement those interfaces that are truly used:

    type IConnString = abstract Get        : string
    type ICapacity   = abstract Get        : int
    type IDbFuncs    = abstract ReadRsrv   : string -> DateTime -> Reservation list
                       abstract CreateRsrv : string -> Reservation -> int

    let connectionStringR   (inj:#IConnString) = inj.Get        
    let capacityR           (inj:#ICapacity  ) = inj.Get        
    let readReservationsR   (inj:#IDbFuncs   ) = inj.ReadRsrv   
    let createReservationR  (inj:#IDbFuncs   ) = inj.CreateRsrv 

Here, is key to use the generic version of the interface: **`(inj:#IConnString)`** instead of **`(inj:IConnString)`** which would impide combining different interfaces.

## Declaring dependencies - **FsDepend**

In **FsDepend** the dependencies are declared using a default value/implementation. The name of the default implementation is used to track/replace the dependencies. If they are not replaced/injected then the default implementation is used. 

    let capacity         = 100
    let connectionString = "some connection string"
    let readReservations (connectionString:string) (date:DateTime) : Reservation list = failwith "readReservations Not Implemented"
    let createReservation (connectionString:string) (reservation:Reservation) : int = failwith "createReservation Not implemented"

    let connectionStringD   = Depend.depend0 <@ connectionString  @>
    let capacityD           = Depend.depend0 <@ capacity          @>
    let readReservationsD   = Depend.depend2 <@ readReservations  @>
    let createReservationD  = Depend.depend2 <@ createReservation @>

## Using Dependencies - **FsDepend**

**FsDepend** must be used as an applicative, fetching all the elements first:

    let tryAcceptD = Depend.depend {
        let! connectionString   = connectionStringD
        let! capacity           = capacityD
        let! readReservations   = readReservationsD
        let! createReservation  = createReservationD

 and then returning the function:

        return
            fun reservation ->
                let reservedSeats =
                    readReservations connectionString reservation.Date |> List.sumBy (fun x -> x.Quantity)
                if reservedSeats + reservation.Quantity <= capacity
                then createReservation connectionString { reservation with IsAccepted = true } |> Some
                else None
    }

This form is more efficient because the injection happens only once. It also allows to track all the dependencies which can be printed.


## Using Dependencies - **Reader** ~Monad~ Applicative

Although the **Reader** Monad does not require to be used this way there is anyway a speed advantage to using it the same way:

    let tryAcceptR() = reader {
        let! connectionString   = connectionStringR
        let! capacity           = capacityR
        let! readReservations   = readReservationsR
        let! createReservation  = createReservationR

        return
            fun reservation ->
                let reservedSeats =
                    readReservations connectionString reservation.Date |> List.sumBy (fun x -> x.Quantity)
                if reservedSeats + reservation.Quantity <= capacity
                then createReservation connectionString { reservation with IsAccepted = true } |> Some
                else None
    }

Here `tryAcceptR` needs to be declared as a unit function (`let tryAcceptR() = ` instead of `let tryAcceptR =`) to avoid [Value Restriction Error](https://stackoverflow.com/search?q=Value+restriction+%5Bf%23%5D) or 
its cousin [Invalid Forward Reference](https://stackoverflow.com/search?q=invalid+forward+reference+%5Bf%23%5D) which can be baffling.

## Injecting Dependencies - **Reader** Monad
To obtain the final version of a **Reader** monad function we need to declare a type that implements all the interfaces required:

    type Inject(connectionString, capacity, readReservations, createReservation) =
        interface IConnString with member __.Get              = connectionString       
        interface ICapacity   with member __.Get              = capacity               
        interface IDbFuncs    with member __.ReadRsrv   p1 p2 = readReservations  p1 p2
                                   member __.CreateRsrv p1 p2 = createReservation p1 p2

and then call `Reader.run` with an instance of that type:

    let tryAccept = 
        tryAcceptR()
        |> Reader.run (Inject(
                                connectionString  = "Some connection"
                              , capacity          = 50 
                              , readReservations  = (fun _ _ -> []        ) 
                              , createReservation = (fun _ r -> r.Quantity) 
                            ))

## Injecting Dependencies - **FsDepend**
With **FsDepend** we call `Depend.resolver` passing a list of only those elements that need to be replaced. Those not replaced will use the default values.

    let tryAccept = 
        tryAcceptD
        |> Depend.resolver 
            [   Depend.replace0 <@ Globals.capacity     @> 50 
                Depend.replace2 <@ DB.readReservations  @> (fun _ _ -> []        ) 
                Depend.replace2 <@ DB.createReservation @> (fun _ r -> r.Quantity) 
            ]

Notice how `connectionString` is not replaced so the default value is used.

## Printing dependencies - **FsDepend**
With **FsDepend** we can take a Depend object and list the dependencies:

    printfn "%O" tryAcceptD

produces:

    FSI_0012.CommonDefs+DB.createReservation           <fun:getName2@39-2>
    FSI_0012.CommonDefs+DB.readReservations            <fun:getName2@39-2>
    FSI_0012.CommonDefs+Globals.capacity               100
    FSI_0012.CommonDefs+Globals.connectionString       "some connection string"

# Conclusions

As you can see there are some, although not too many, stylistic differences between the 2 alternatives. **Reader** Monad requires some extra boiler plate, having to declare interfaces and injection types, but nothing too dramatic.

In the end both options do the job well, it is up to the developer to choose which one they prefer.
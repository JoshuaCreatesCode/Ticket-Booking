# Ticket Booking System (Java Console)
IT-OOPROG21 Final Project

**Members / Section:**  Joshua Bontuyan   BSIT 2A, Earl Adrian Manaba BSIT 2A

## Features
- Preloaded event (name, date, time) and 12 seats (4 VIP, 8 Regular) in a `Seat[]` array
- Menu: View seats, Book seats, Cancel (optional), Exit
- Book several seats in one booking (enter 0 to finish)
- Ticket summary with event, date, time, each seat price and total
- Rejects unknown seats, already-booked seats, duplicate seats, empty bookings, wrong menu numbers, and letters instead of numbers

## How to run
```
javac *.java
java BookingApp
```

## Class diagram
```
        <<interface>>
         Bookable
       + book()  + cancel()
             ^
             | implements
     <<abstract>> Seat
  - seatNumber, seatType, basePrice, booked
  + abstract getPrice()
  + book(), cancel(), displayInfo()
        ^                 ^
        |                 |
   RegularSeat         VipSeat
   getPrice()          getPrice() = base + 150

   Event (name, date, time)       BookingApp (main, menu, workflow)
```

## Files and suggested split
| File | Role | Suggested owner |
|---|---|---|
| Bookable.java | Interface |      |
| Seat.java | Abstract parent |      |
| RegularSeat.java | Child class |    |
| VipSeat.java | Child class |      |
| Event.java | Event details |      |
| BookingApp.java | Main, menu, booking loop, summary |      |

## OOP concepts
| Concept | Where |
|---|---|
| Classes and constructors | `new VipSeat("A1", 350.00)` |
| Encapsulation | private fields in `Seat`; status changed only by `book()` / `cancel()` |
| Inheritance and abstraction | `Seat` -> `RegularSeat`, `VipSeat`; abstract `getPrice()` |
| Polymorphism | `for (Seat s : seats) s.displayInfo();` |
| Interface | `Bookable b = chosen[i]; b.book();` |
| Program logic | arrays, menu loop, switch, input validation |

## Contributions
Joshua Bontuyan:  
Earl Adrian Manaba: 

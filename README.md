# ShipFlow - Java Abstract Classes

This is a Java console application for processing different shipment orders.

## Project description

The project demonstrates:
- one interface,
- one abstract class,
- concrete subclasses,
- polymorphism,
- Template Method pattern.

## Classes

- `SummaryPrintable` - interface with `buildSummaryLine()` method.
- `ShipmentOrder` - abstract class with common fields and the final `processOrder()` template method.
- `DomesticCourierShipment` - domestic courier shipment implementation.
- `PickupPointShipment` - pickup point shipment implementation.
- `InternationalShipment` - international shipment implementation.
- `Main` - runs the test scenario.

## How to run

Compile:

```bash
javac src/*.java

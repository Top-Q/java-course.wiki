# Create Car Class

Implement a car management system using object oriented methodology

## Car
First create an abstract car the your car will inherit from. The car should have:
* Engine
* Wheels
* Seats
* Gear Type - Implement as enum
* Doors
* Max speed
* Manufacture - Implement as enum
* Model name
* Gear state
* Speed

The car should have expose a few methods like:
* Accelerate - Affects the car speed
* Brake - Affects the car speed
* Shift gear - Affects the gear state
* And more....

Implement setters and getters for all the required properties
Implement constructor(s)

## Engine
Implement an engine class. Engine can be DIESEL, GASOLINE_95, GASOLINE_98, GAS, ELECTRIC

It should also have the following properties:

* Volume
* Horse power
* serial number

## Private Car

Implement a private car class that will inherit from the Car class

## Track
Implement a track class that will inherit from the Car class. It should have the following properties:

* maxWeight
* currentLoadWeight


## Garage Management
Implement a garage management class that will make use of the classes you have just implemented.
Classes  -> Vehicles

abstract Vehicle

- String licensePlate

- enum color

Car(M)  MotorCycle(S)  Bus(L)      Truck(XL)

class ParkingLot(zipCode: Integer)

- placeVehicle(vehicle)

class Spot(id Long, size: enum)

Stacks for parking spots
     
placeVehicle O(1) + put in HashMap

Spot: removeVehicle(vehicle: Vehicle)

      LookUp HashMap()

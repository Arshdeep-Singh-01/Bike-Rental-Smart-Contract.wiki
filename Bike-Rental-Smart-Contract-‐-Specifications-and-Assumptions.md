## Assumptions
- The **distance traveled** by the bike is calculated as a random value between 50 to 100.
- The **minRate** (rate per minute) is randomly selected between 1 to 5 wei.
- The **base price** for renting a bike is fixed at 1 wei.
- A minimum deposit of **3000 wei** is required when renting a bike.

## Functionality

### Initial Setup
- During the deployment of the contract, the owner initializes the system with a set number of bikes, passed as an argument to the constructor.

### Registering a Bike
- **Function Used**: `registerBike()`
  - Only the contract owner can register new bikes.
  - Each bike is assigned a unique `bikeId`.
  - The `bikeId` is assigned based on the current length of the `bikes` mapping.

### Renting a Bike
- **Function Used**: `rentBike(uint256 bikeId)`
  - Input: `bikeId` of the bike to be rented.
  - If a bike is currently rented, the function will return **"Bike is not available"**.
  - The deposit amount must be **greater than 3000 wei**, otherwise the function will return **"Deposit should be greater than 3000 wei"**.
  - Once a bike is successfully rented, its details (availability, renter, rental time) are updated in the `bikes` mapping.

### Getting List of Bikes Rented by Me
- **Function Used**: `getMyrentedBikes()`
  - This function takes no arguments.
  - It returns a list of bike IDs that have been rented by the current caller.

### Getting List of Available (Not Rented) Bikes
- **Function Used**: `getAvailableBikes()`
  - This function takes no arguments.
  - It returns a list of bike IDs that are currently available for rent.

### Getting List of All Rented Bikes
- **Function Used**: `getAllRentedBikes()`
  - This function takes no arguments.
  - Only the contract owner can call this function.
  - It returns a list of bike IDs that are currently rented by any user.

### Returning a Bike
- **Function Used**: `returnBike(uint256 bikeId)`
  - Input: `bikeId` of the bike to be returned.
  - Only the current renter of the bike can return it.
  - If the bike has already been returned, the function will return **"Bike already returned"**.
  - Upon return, the **rental fee** is calculated and transferred to the owner.
  - The remaining deposit (**deposit - rental fee**) is refunded to the renter.
  - The average speed of the bike is calculated based on a random distance.
  - The bike's details are reset in the `bikes` mapping after the return process.

### Fee and Speed Calculations
- The **rental fee** is calculated based on the duration the bike was rented, with a **minRate** between 1 to 5 wei.
- The **average speed** is calculated based on a random distance between 50 and 100 units.

## Summary of Functions

| Function                | Purpose                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------|
| `registerBike()`         | Registers a new bike in the system. Can only be called by the owner.                                |
| `rentBike(bikeId)`       | Allows a user to rent an available bike by providing the `bikeId` and depositing at least 3000 wei. |
| `getMyrentedBikes()`     | Returns the list of bikes rented by the caller.                                                     |
| `getAvailableBikes()`    | Returns a list of bike IDs that are available for rent.                                             |
| `getAllRentedBikes()`    | Returns the list of all bikes rented by users. Only the owner can call this function.               |
| `returnBike(bikeId)`     | Allows the current renter to return a bike and get their deposit back minus the rental fee.         |

## Notes
- This contract was tested on the **Sepolia Test Network** using **Remix IDE**.
- MetaMask was used for managing transactions and interactions with the contract.


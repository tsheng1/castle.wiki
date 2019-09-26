```
entities: {
  users: {
    1: {
      id: 1,
      firstName: Tony,
      lastName: Sheng,
      bookings: [1],
    }
    2: {
      id: 2,
      firstName: Christine,
      lastName: Lee,
      bookings: [2],
    }
  }

  homes: {
    1: {
      id: 1,
      location: New York,
      bookerId: 1,
      pricePerNight: 50,
    }
    2: {
      id: 2,
      location: London,
      bookerId: 2,
      pricePerNight: 85,
    }
  }

  reviews: {
    1: {
      id: 1,
      userId: 1,
      homeId: 1,
      rating: 4,
      review: "Nice, clean place",
    }
    2: {
      id: 2,
      userId: 2,
      rating: 2,
      review: "Terrible stay",
    }

  }

}
```
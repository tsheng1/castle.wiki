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

  bookings: {
    1: {
      id: 1,
      user_id: 1,
      home_id: 1,
      start_date: 9/10/2019,
      end_date: 9/15/2019,
      num_guests: 3,
    }
    2: {
      id: 2,
      user_id: 2,
      home_id: 2,
      start_date: 10/12/2019,
      end_date: 10/16/2019,
      num_guests: 1,
    }
  }

  homes: {
    1: {
      id: 1,
      location: New York,
      bookerId: 1,
      pricePerNight: 50,
      longitude: 50.0,
      latitude: 50.0,
      num_bedrooms: 2,
      num_bathrooms: 1,
      max_guests: 3,
      reviews: [2],
    }
    2: {
      id: 2,
      location: London,
      bookerId: 2,
      pricePerNight: 85,
      longitude: 100.0,
      latitude: -100.0,
      num_bedrooms: 1,
      num_bathrooms: 1,
      max_guests: 2,
      reviews: [1]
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

  session: { currentUserId: 2 }
  
  ui: {
    loading: true/false
  }

  errors: {
    login: ["Incorrect username/password combination"],
    bookings: ["Dates entered are unavailable", "Must be logged in to create a booking"]
  }

}
```
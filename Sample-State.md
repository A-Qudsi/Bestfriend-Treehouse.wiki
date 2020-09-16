```
{
       entities: {
          users: {
              1: { 
                 id: 1,
                 email: Ad3llQ101@gmail.com,
                 fname: Adel,
                 lname: Qudsi,
                 date_of_birth: 01-01-1991
                 }

              2: {
                 id: 2,
                 email: testing@gmail.com,
                 fname: test,
                 lname: ing,
                 date_of_birth: 05-12-1991
                 }
                 };

          spots: {
              1: {
                 id: 1,
                 name: "TreeHouse 1",
                 description: "spacious treehouse for many",
                 price: 200,
                 max_guests: 6,
                 amenities: [wifi, laundry, air conditioning, parking],
                 num_bedrooms: 3,
                 num_beds: 2
                 num_bathrooms: 2,
                 address: "555 TreeHouse Road.",
                 city: "Treehouseville",
                 latitude: 23.2332434,
                 longitude: 43.234432,
                 hostId: 1
                 }
                 };

        reviews: {
              1: {
                 id: 1,
                 spotId: 1,
                 userId: 1,
                 name: User[spotId].fname (Adel)
                 rating: 5,
                 body: "Best TreeHouse EVER!"
                 date: "September 2020"
                 }

              2: {
                 id: 2,
                 spotId: 1,
                 userId: 2,
                 name: User[spotId].fname (test)
                 rating: 1,
                 body: "Worst TreeHouse EVER!"
                 date: "September 2020"
                 }
                 };

   reservations: {
              1: {
                 id: 1.
                 start_date: 09-01-2020,
                 end_date: 09-10-2020,
                 number_guests: 5,
                 spot_id: 1,
                 guest_id: 1	
                 }
                 };
};


 

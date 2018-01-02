The table 'room' stores the information about room and contains such fields and its types as:

| Field Name 	      | Type 	 |
|---------------------|----------|
| _id	     	      | ObjectID |
| hotel_id 	      | ObjectID |
| type_of_room        | String	 |
| guest_amount        | Number	 |
| price		      | Number	 |
| aditional_service[] | String	 |

As we use MongoDB id has type ObjectID. The field hotel_id stores the hotel id of the room. The fields type_of_room stores information about room type (Lux, Halflux, Standard, Economy). The guest_amount stores number of guest that can live in the room. And field price stores price of the room. The aditional_services stores array of room aditional services (wifi, bar, TV etc.).
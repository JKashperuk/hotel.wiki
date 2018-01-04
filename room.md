The table 'room' stores the information about rooms and contains such fields and its types as:

| Field Name 	      | Type 	 |
|---------------------|----------|
| _id	     	      | ObjectID |
| hotel_id 	      | ObjectID |
| type_of_room        | String	 |
| guest_amount        | Number	 |
| price		      | Number	 |
| aditional_service[] | String	 |
| created_date        | Date	 |
| updated_date        | Date	 |

As we use MongoDB, the id has the type ObjectID. The field hotel_id stores the hotel id of the room. The field type_of_room stores information about the type of the room (Lux, Halflux, Standard, Economy). The field guest_amount stores the number of guests that can live in the room. And the field price stores the price of the room. The field aditional_services stores the array of additional services for a room(wifi, bar, TV etc.). The fields created_date and updated_date are used for tracking any changes.
The table 'booking' stores the information about hotel booking and contains such fields and its types as:

| Field Name   | Type 	  |
|--------------|----------|
| _id	       | ObjectID |
| hotel_id     | ObjectID |
| room_id      | ObjectID |
| user_id      | ObjectID |
| created_date | Date     |
| updated_date | Date     |
| total_price  | Number	  |

As we use MongoDB id has type ObjectID. The field hotel_id stores the hotel id that are booking. The field room_id stores the room id that are booking. The field user_id stores the user id who book the room in the hotel. The created_date is date of booking creation and updated_date is date of updating the booking. The field total_price stores total price that must be paid.
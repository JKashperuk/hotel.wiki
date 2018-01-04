The table 'booking' stores the information about hotel booking and contains such fields and its types as:

| Field Name     | Type     |
|----------------|----------|
| _id	         | ObjectID |
| hotel_id       | ObjectID |
| room_id        | ObjectID |
| user_id        | ObjectID |
| check_in_date  | Date     |
| check_out_date | Date     |
| total_price    | Number   | 
| created_date   | Date	    |
| updated_date   | Date	    |

As we use MongoDB, the id has type ObjectID. The field hotel_id stores the id of the hotel which is booked. The field room_id stores the id of the room that is booked. The field user_id stores the id of the user who books the room in the hotel. The check_in_date is the date of arrival and check_out_date is the date of leaving. The field total_price stores total price that must be paid. The fields created_date and updated_date are used for tracking any changes.
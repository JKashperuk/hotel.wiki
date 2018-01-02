The table 'review' stores the reviews about hotel and contains such fields and its types as:

| Field Name   | Type 	  |
|--------------|----------|
| _id	       | ObjectID |
| hotel_id     | ObjectID |
| user_id      | ObjectID |
| text         | String   |
| mark	       | Number	  |
| created_date | Date	  |
| updated_date | Date	  |

As we use MongoDB, the id has the type ObjectID. The field hotel_id stores the hotel id of the review. The field user_id stores the user id that is left the review. The field text contains the text of the review. The field mark is the hotel mark that is left by the user. The created_date is the date of creation and updated_date is the date of updating the review.
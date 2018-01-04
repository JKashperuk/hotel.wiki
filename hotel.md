The table 'hotel' stores the information about hotels and contains such fields and its types as:

| Field Name 	      | Type 	 |
|---------------------|----------|
| _id	     	      | ObjectID |
| address_id 	      | ObjectID |
| name                | String   |
| phone    	      | String	 |
| aditional_service[] | String	 |
| created_date        | Date	 |
| updated_date        | Date	 |

As we use MongoDB, the id has the type ObjectID. The field address_id stores the hotel address id. The fields name and phone store the name of the hotel and its phone. The aditional_services stores an array of the hotel additional services (wifi, bar, TV etc.). The fields created_date and updated_date are used for tracking any changes.
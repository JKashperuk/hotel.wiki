The table 'hotel' stores the information about hotels and contains such fields and its types as:

| Field Name 	      | Type 	 |
|---------------------|----------|
| _id	     	      | ObjectID |
| address_id 	      | ObjectID |
| name                | String   |
| phone    	      | String	 |
| aditional_service[] | String	 |

As we use MongoDB id has type ObjectID. The field address_id stores the hotel address id. The fields name and phone store hotel name and phone. The aditional_services stores array of hotel aditional services (wifi, bar, TV etc.).
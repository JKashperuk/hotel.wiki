The table 'address' stores the address of hotels and contains such fields and its types as:

| Field Name   | Type     |
|--------------|----------|
| _id	       | ObjectID |
| country      | String	  |
| city         | String   |
| street       | String	  |
| building     | String   |
| created_date | Date	  |
| updated_date | Date	  |

As we use MongoDB, the id has type ObjectID. The fields country, city, street and building store String values such as country name, city name, street name, and building number. The fields created_date and updated_date are used for tracking any changes.
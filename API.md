
URL | Verb | Payload | Note
-- | -- | -- | --
/api/customers | POST | `{    Email,    phoneNumber,    name} `| Creates a new customer
/api/customers/:id | GET |   | Retrieves customer info
/api/customers/:id | PUT | `{    phoneNumber,   name}` | Updates a customer info
/api/customers/:id | DELETE |   | Deletes the customer
/api/customers | GET |   | Get all customers
/api/customers/:id/sneakers | GET |   | Get sneaker collection for a customer
/api/customers/id:/sneakers | POST | `{   model,    size} ` | Add a new sneaker to ca customer’s sneaker collection
/api/customers/id:/sneakers/:sneakerId | GET |   | Retrieve a sneaker info owned by a given customer
/api/sneakers/:sneakerId | GET |   | Retrieve a sneaker info, regardless of ownership
/api/customers | DELETE |   | Deletes all customers
/api/customers/:id/sneakers | DELETE |   | Deletes specific customer’s sneakers
/api/sneakers/:sneakerId | GET |   | Retrieve info on a specific sneaker from all customers

</div></b>
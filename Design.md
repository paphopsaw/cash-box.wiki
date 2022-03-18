## Data
Center
* ID
* Name
* Address
* Balance THB
* Balance USD

Truck
* ID
* Location

CIT (Cash-in-transit)
* ID
* Sender ID (Center)
* Receiver ID (Center)
* Amount THB
* Amount USD
* Status (Generated, Received, Delivered, Confirmed)
* Time created
* Time received
* Delivery truck ID
* Time delivered
* Amount THB confirmed
* Amount USD confirmed
* Time confirmed


## API
Delivery management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- |
| GET    |/api/delivery-management/cit/{id} | Get information about CIT |  | JSON
| POST   |/api/delivery-management/cit | Create new CIT | JSON |
| POST   |/api/delivery-management/cit/{id}/receive | Set status to "Received" and update delivery truck info | JSON |
| POST   |/api/delivery-management/cit/{id}/deliver | Set status to "Delivered" | JSON |
| POST   |/api/delivery-management/cit/{id}/confirm | Set status to "Confirmed" and update cash amount received | JSON |

Truck management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- |
| GET    |/api/truck-management/truck/{id} | Get information about a truck | | JSON
| POST   |/api/truck-management/truck/{id}/updateLocation | Update location of a truck | | JSON

Center management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- |
| GET    |/api/center-management/center/{id} | Get information about a center | | JSON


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
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | Caller |
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- | ------ |
| GET    |/api/delivery-management/cit/{id} | Get information about CIT |  | JSON | Center
| POST   |/api/delivery-management/cit | Create new CIT | JSON | | Center
| POST   |/api/delivery-management/cit/{id}/receive | Set status to "Received" and update delivery truck info | JSON | | Truck
| POST   |/api/delivery-management/cit/{id}/deliver | Set status to "Delivered" | JSON | | Truck
| POST   |/api/delivery-management/cit/{id}/confirm | Set status to "Confirmed" and update cash amount received | JSON | | Center

Truck management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | Caller |
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- | ------ |
| GET    |/api/truck-management/truck/{id} | Get information about a truck | | JSON | Dashboard
| POST   |/api/truck-management/truck/{id}/updateLocation | Update location of a truck | JSON | | Truck IoT

Center management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | Caller |
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- | ------ |
| GET    |/api/center-management/center/{id} | Get information about a center | | JSON | Dashboard
| POST   |/api/center-management/center/{id}/updateBalance | Update balance of the center | JSON | | Center 


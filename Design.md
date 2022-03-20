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
* Time updated

CIT (Cash-in-transit)
* ID
* Sender ID (Center)
* Receiver ID (Center)
* Amount THB
* Amount USD
* Status (Generated, Received, Delivered, Confirmed)
* Time last updated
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
| GET    |/api/delivery-management/cit/{id} | Get information about a CIT |  | JSON | Center
| GET    |/api/delivery-management/cit/{id}/label | Get information about a CIT only for label (no amount) |  | JSON | Center (Label generator)
| GET    |/api/delivery-management/cits/{year}/{month}/{date} | Get CITs last updated in specific date |  | JSON | Report generator
| POST   |/api/delivery-management/cit | Create new CIT | JSON | | Center
| POST   |/api/delivery-management/cit/{id}/receive | Set status to "Received" and update delivery truck info | JSON | | Truck
| POST   |/api/delivery-management/cit/{id}/deliver | Set status to "Delivered" | JSON | | Truck
| POST   |/api/delivery-management/cit/{id}/confirm | Set status to "Confirmed" and update cash amount received | JSON | | Center

Truck management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | Caller |
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- | ------ |
| GET    |/api/truck-management/truck/{id} | Get information of a truck | | JSON | Dashboard
| GET    |/api/truck-management/trucks | Get information of all trucks | | JSON | Dashboard
| POST   |/api/truck-management/truck/{id}/updateLocation | Update location of a truck | JSON | | Truck IoT

Center management
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | Caller |
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- | ------ |
| GET    |/api/center-management/center/{id} | Get information about a center | | JSON | Dashboard


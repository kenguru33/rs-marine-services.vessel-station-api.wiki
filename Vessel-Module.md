# Retrieves and writes vessels objects to the API.

## Query Params
**include**
* state
* state.stateCategory
* class
* capabilities
* station
* type
* communicationEquipments.type
* inspectors
* maintenances
* maintenances.approvedBy

**filter**
* name
* rs
* type
* state
* class

### How to use include to get responses with relations
Include vessel _state_ in the response:
`https://rs-vessel-station-api.rs.no/vessel?include=state`

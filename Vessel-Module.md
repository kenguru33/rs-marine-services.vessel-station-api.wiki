# Retrieves and writes vessels objects to the API.

## Query Params
**include**
* **state** _includes vessel state e.g. "Ledig på base"_
* **state.stateCategory** _incudes vessel state category e.g. "Operativ"_
* **class** _Vessel class e.g. "Skomvær-klassen"_
* **capabilities** _includes capabilities e.g. "Dykker"_
* **station** _includes vessel station e.g. "Skjærhalden"
* **type** _includes vessel type e.g. "Ambulanse"_
* **communicationEquipments.type** _includes vessel communication equipments e.g. "VHF"_
* **inspectors** _includes vessel inspectors "Ivar S. Inspektør"_
* **maintenances** _includes vessel planned maintenances_ 
* **maintenances.approvedBy** _includes vessel maintenances approvers .e.g. "Tony Johansen"

**filter**
* name
* rs
* type
* state
* class

### How to use include to get responses with relations
**get requests**
Include vessel _state_ in the response:
`https://rs-vessel-station-api.rs.no/vessel?include=state`
`https://rs-vessel-station-api.rs.no/vessel/1?include=state`
# Retrieves and writes vessels objects to the API.

## Query Params
**include**
* **state** _- includes vessel state e.g. "Ledig på base"_
* **state.stateCategory** _incudes vessel state category e.g. "Operativ"_
* **class** _- includes vessel class e.g. "Skomvær-klassen"_
* **capabilities** _- includes capabilities e.g. "Dykker"_
* **station** _- includes vessel station e.g. "Skjærhalden"_
* **type** _- includes vessel type e.g. "Ambulanse"_
* **communicationEquipments.type** _- includes vessel communication equipments e.g. "VHF"_
* **inspectors** _- includes vessel inspectors "Ivar S. Inspektør"_
* **maintenances** _- includes vessel planned maintenances_ 
* **maintenances.approvedBy** _- includes vessel maintenances approvers .e.g. "Tony Johansen"_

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
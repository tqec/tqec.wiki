The service comprises two disparate components:

* A Python package, providing an abstraction layer to Stim and Cirq
* A React based circuit editor

![TQEC Architecture](https://github.com/QCHackers/tqec/assets/16883876/3dcb517d-d1c2-43bd-98a7-5f8ec0e8e538)

The blue components are those needed for the MVP. The black arrows indicate features that aren't yet implemented, but would be essential if we were to make the service truly "on the cloud". For now, we restrict circuit exports to the user's local filesystem.

## Frontend components

### Task flow

- [X] Task 1: User specifiable unit cell

Users specify a constellation of qubits and an accompanying set of grid squares, which are then used to populate the entire grid with qubits according to the specified pattern.

- [ ] Task 2 Circuit editor
- [ ] Task 3: Tile builder
- [ ] Task 4: Templating

### Other considerations

* User data should be persisted to local storage, including unit cell.

## Backend components
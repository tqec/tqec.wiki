The service comprises two disparate components:

* A Python package, providing an abstraction layer to Stim and Cirq
* A React based circuit editor

![TQEC Architecture (2)](https://github.com/QCHackers/tqec/assets/16883876/3dcb517d-d1c2-43bd-98a7-5f8ec0e8e538)

The blue components are those needed for the MVP. The black arrows indicate features that aren't yet implemented, but would be essential if we were to make the service truly "on the cloud". For now, we restrict circuit exports to the user's local filesystem.
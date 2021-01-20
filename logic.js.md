logic.js contains the constructors and helper functions for all logic gates.  

**Current Constructors** : pin(), andGate(), orGate(), xorGate(), constantGate(), switchGate(), led(), buffer(), sender(), receiver(), 

### Functions
- `connect(a, b) :` Takes in 2 gates, *a* and *b* and uses the *connections.push()* function to connect the 2 gates.
- `nextState(circuit, prevState)` : 
- `findSender(receiver circuit)` : takes in the *receiver* argument and returns its corresponding sender gate.
- `nextState(circuit, prevState)` : Function used to represent the current state of the simulation for the given circuit. If no `prevState` is passed then the function will create a new state.
- `getInputs(gate, state)` : Helper function of the `nextState` function. Returns a list of input booleans for the gate given the current simulation state.
- `getOutputs(gate state)` : Helper function of the `nextState` function. Returns a list of output booleans for the gate given the current simulation state. 
- `renumber(circuit)` :  renumbers the IDs of the given `circuit` so that there are no colliding or duplicate IDs

### Arrow Functions
- `getValidPins = (gates) =>` : Creates an object containing all the IDs of valid pints for the given gates.
- `removeInvalidConnections = (gates =>)` : Returns a new list of gates from the given list of gates with the connections to invalid pins removed.
- `getDuplicateSenderLabels = (gates) =>` : Returns a list of all the labels that are used by 2 or more senders. Used to make sure there are no duplicate senders
`dumpProject = (circuit, currentPage) =>` : Stores the project as a string. Can be loaded using the `loadProject` function.
- `loadProject = (data) =>` : parses through the file created by `dumpProject`
logic.js contains the constructors and helper functions for all logic gates.  

**Current Constructors** : pin(), andGate(), orGate(), xorGate(), constantGate(), switchGate(), led(), buffer(), sender(), receiver(), 

### Functions
- **connect(a, b) :** Takes in 2 gates, *a* and *b* and uses the *connections.push()* function to connect the 2 gates.
- **nextState(circuit, prevState) :** 
- **findSender(receiver circuit) :** takes in the *receiver* argument and returns its corresponding sender gate.
- **getInputs(gate, state) :** Returns a list of input booleans for the gate given the current simulation state.
- **getOutputs(gate state) :** Returns a list of output booleans for the gate given the current simulation state. 
- **ss :**
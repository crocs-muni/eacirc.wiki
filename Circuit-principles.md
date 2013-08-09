Each circuit is internally represented as an array of *unsigned longs* (defined by constant _GENOME_ITEM_TYPE_). These unsigned longs are virtually composed in layers of two types: 
* connector layers (defining connections between nodes) and 
* function layers (defining function nodes).
Connector and function layers are alternating, starting with connector layer.

## Connector layers

Connectors define relative offsets of nodes connected to corresponding node. Each internal node has at most _numConnectors_ connections (value from global settings). The leftmost connectible node has connector value of 2^0=1, the rightmost has connector value of 2^( _numConnectors_ - 1).

Connector number is computes as sum of all present connectors. If _numConnectors_ is even, connectors are shifted half-a-slot to the left (see example). Edge connectors are wrapper to the other side.

```
example: numConnectors = 4
1_0   1_1   1_2   1_3   1_4   1_5
       \-----\-----|-----/            (no other connectors applicable)
                   |
2_0   2_1   2_2   2_3   2_4   2_5
```

Connectors in the first and last layers are relative as well, but the restriction of numConnectors does not apply. Restriction of _sizeInputLayer_ and _sizeOutputLayer_ are taken instead.

**BEWARE!**  
Connectors in text outputs are absolute for easier input/output. See output files description for more information.

## Function layers

The rightmost byte of unsigned long denotes function used (according to constants in _EACConstants.h_). The leftmost byte is a number used as the first argument of the node, if such is required (if not required, its value is ignored).

### Functions allowed in the circuits

For now, older function description from configuration file:
 * **FNC_NOP**  
   no operarion - passes input to output unchanged
 * **FNC_OR**  
   bitwise or - logical disjunction/addition of inputs
 * **FNC_AND**  
   bitwise and - logical conjunction/multiplication of inputs
 * **FNC_CONST**  
   constant - passes a constant as output
 * **FNC_XOR**  
   bitwise exclusive or - exclusive logical disjunction/addition of inputs
 * **FNC_NOR**  
   bitwise Pierce - negation of bitwise or of inputs
 * **FNC_NAND**  
   bitwise Sheffer - negation of bitwise and of inputs
 * **FNC_ROTL**  
   rotation left - left bit rotation of the input  
   TBD: how many inputs are allowed?
 * **FNC_ROTR**  
   rotation right - right bit rotation of the input  
   TBD: how many inputs are allowed?
 * **BITSELECTOR**  
   TBD: description
 * **FNC_SUM**  
   sum - addition of all the inputs
 * **FNC_SUBS**  
   substraction - substracts all inputs from the result of the function on the same position one layer above
 * **FNC_ADD**  
   addition - adds all inputs to the result of the function on the same position one layer above
 * **FNC_MULT**  
   multiplication - multiplies all the inputs
 * **FNC_DIV**  
   integral division - divides the result of the function on the same position one layer above by the inputs  
   TBD: really unlimited number of inputs?
 * **FNC_READX**  
   input read - return the input on index equal to input (the only way to access input bytes with bigger indexes than selector layer size)  
   TBD: how many inputs?
 * **FNC_EQUAL**  
   are inputs equal? (TBD: input processing? output format?)
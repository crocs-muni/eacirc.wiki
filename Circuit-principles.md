To be added.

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
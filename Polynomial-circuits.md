Work in progress.

Reason for using polynomial representation can be simpler individuals for evolution, where changes affects the result less, than changes in circuits, so the evolution may run smoother. Another reason is implementation, which is using GAlib representation for individuals, which is transparent to library, so we can use more options from the library.

## Idea of the structure of polynomial representation

In polynomial representation, each individual (distinguisher) is combined from _outputLength_'s of polynomials. Each polynomial is in algebraic normal form (ANF), where terms are XORed and variables in term are ANDed and is evaluated to one bit of the output.

  Polynomials   | Bits of output
  -------------  | -------------
  (x<sub>1</sub>)  | 1
  (x<sub>1</sub> & x<sub>2</sub>) ^ (x<sub>1</sub> & x<sub>4</sub> & x<sub>5</sub>) ^ ()  | 1
  (x<sub>2</sub> & x<sub>3</sub> & x<sub>4</sub>)   | 0
  _empty polynomial_  | 0

Where number of lines is size of the output (used for evaluator). Terms are in parenthesis in this example. Null term () is evaluated to 1 (it is not possible to express zero term - it is not needed). Empty polynomials is evaluated to 0.

## Internal representation

### Terms
Term is stored in the internal vector in this way:
* x<sub>0</sub>  .. x<sub>63</sub>  goes to the vector[0]
* x<sub>64</sub> .. x<sub>127</sub> goes to the vector[1] ...

Where x<sub>0</sub> is 0 if variable is not used in term, or 1 if it is used in term.

## Evolution possibilities

TBA
# JVM Simulator

  Thanks to JVM Simulator is EACirc able to execute parts of Java bytecode within its nodes. These parts are chosen randomly by choosing a line number to start and a number of instructions to invoke. Besides this page can be more information about how does it work found in code comments in file _**JVMSimulator.h**_.

## Structure of bytecode

  JVM Simulator included in EACirc for its successful run requires JVM instructions which are loaded from a special file called bytecode. Moreover, JVM Simulator expects the bytecode in exact form. An example of bytecode structure can be found [**here**](wiki/resources/Tangle.dis) or also on internal wiki, where there are more examples. During creating of the new bytecode for EACirc JVM Simulator, one should be careful of tabs, spaces etc. When bytecode is not in expected format EACirc fails.
  
## Configuration of JVM Simulator

  EACirc in branch jvmsim requires one more value in the configuration file. The value **EACIRC/GATE_CIRCUIT/JVM_FILENAME** determines the name of a file, which contains jvm instructions (bytecode), to be loaded.
  
  Then the only thing you need to do is enable JVM nodes by setting **EACIRC/GATE_CIRCUIT/ALLOWED_FUNCTION/FNC_JVM** to 1. If you want EACirc to use only JVM nodes you must set other functions to 0.
  
## How it works

### Bytecode loading

  In the beginning of the run of EACirc, program loads file with name **EACIRC/GATE_CIRCUIT/JVM_FILENAME**, all functions with their instructions are saved within JVMSimulator class and then used only from memory, the file is no longer used. Loading of bytecode can be found in function:

    int JVMSimulator::jvmsim_init(string fileName);
                                                                                                                                                                                                                                              
  
### JVM nodes parameters 

  In each JVM node there are 4 values saved: 
  
1. First value is number 19 it means that it is JVM node, each function (EACirc functions from **EACIRC/GATE_CIRCUIT/ALLOWED_FUNCTION/\***) has its own number which represents this function. 
2. The Unique number of function from bytecode.
3. Line number within function from 2nd item where emulation starts.
4. A number of instructions to emulate.

All values have to be correct, it means the function from 2nd item has to exist with enough instructions. Parameters are generated so that all of them are correct. Choosing of parameters is performed by function in GateCommonFunctions.cpp file:

    void nodeSetJVMArguments(GENOME_ITEM_TYPE& nodeValue);

### Evaluation 

  Each run of JVM Simulator which belongs to one node contains jvm stack which JVM Simulator uses during evaluation of instructions. In the beginning, all input values are pushed to the stack. After evaluation of all instructions, the result is XOR of values on the stack.

  Evaluation begins with function:
  
    int JVMSimulator::jvmsim_run(int function_number, int line_from, int line_to)
  
  then each instruction is emulated by function:
  
    int JVMSimulator::emulate_ins(struct Pc* PC, int& returnValue);

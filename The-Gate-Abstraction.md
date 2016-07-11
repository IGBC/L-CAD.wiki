L-CAD's simulation is based on an abstraction from the standard logic gate model, which simplifies the problem to a point where simulation becomes a challenge of software engineering. Below is how this abstraction is derived.

Your typical logic gate consists of a set of inputs, a function, and an output. Typically it looks something like this: `===D---` (I'll import images at some point).

The first step toward creating a simulatable gate is to consider the functions of basic logic gates. Compound gates such as `NAND` or `NOR` can be decomposed into the combination of `NOT(AND)` and `NOT(OR)`, therefore we can consider the inversion of the output from a compound gate a separate second stage in the processing of the inputs. That leaves us with two atomic operations: `AND` and `OR`. Finally we need to create a new atomic operation for the humble `NOT` gate, which we forgot. we will define the atomic operation for this as "unity" (`UTY`), which is defined as "input = output, under the condition that only one input is accepted".

Now we have our 3 atomic operations, we can analyse each of them in turn:
OR: 0+0 = 0; 0+1 = 1; 1+0 = 1; 1+1 = 1
AND: 0*0 = 0; 0*1 = 0; 1*0 = 0; 1*1 = 1
Now consider our strange definition of unity; the output is only defined for one input, therefore:
UTY: 0 = 0; 1 = 1;

This table demonstrates the commutative properties of boolean logic. This commutativity allows us to abstract away the individual inputs of any logic gate, making our gate look like the following: `>---[Magic]---<`, where the gate has two endpoints, an input and an output. Both the input and the output can be connected to many other inputs or outputs of the opposing type.  

In implementation if care is taken when defining the links between these endpoints, individual endpoints can be replaced with a generic address for the gate. This leaves a gate with nothing more than a function and an address.
### [Presentation slides](https://docs.google.com/presentation/d/19Gi6qvdddrxKpm5C6mPzxLQkS1loJMsnq5jjXHL4LS0)

# ![logo](https://raw.githubusercontent.com/OpenCircuits/OpenCircuits/master/site/public/img/analog/icons/logo.svg)

### Fall 2019

## Team:

* [![Rylan](https://github.com/Rylander77.png?size=150) Rylan Gupta (Project Manager)](https://github.com/Rylander77)
* [![Rylan](https://github.com/Schmaj.png?size=150) Jonathan](https://github.com/Schmaj)
* [![Rylan](https://github.com/jumpingkangaroo.png?size=150) Christopher](https://github.com/jumpingkangaroo)
* [![Rylan](https://github.com/delaneyaqua.png?size=150) Delaney](https://github.com/delaneyaqua)
* [![Rylan](https://github.com/vincenthuang.png?size=150) Vincent](https://github.com/vincenthuang)

## Project Goals:
* Add analog componentry and functionality to OpenCircuits
* Add analog circuit analysis methods and tools 
* Incorporate interoperability between digital and analog components across both projects

## Semester Goals
* Build off the work and research done during last semester (Spring 2019) 
* Research and assess different approaches to circuit analysis techniques and solutions
* Develop plan to implement aforementioned solutions and / or utilize libraries to achieve the same goal

## NGSpice Summary
NGSpice is a popular open source circuit simulation library. It is written in C, and is used as the back-end for multiple popular commercial circuit simulators and design tools. NGSpice uses a modified BSD license that permits us to use it. It is very well documented, with a comprehensive manual that was updated as recently as September. The main section in this manual that will be relevant to us is the section on its use as a shared library.

### NGSpice as Shared Library
If we used NGSpice as a library, we would have a C wrapper that would take in the netlist of the circuit from our typescript code, translate this netlist into the structs that NGSpice uses, and  translate the output back into something that could be returned to our typescript code. Here, we are going to briefly go over some aspects of using NGSPice as a shared library, including the structs it uses, the netlist format, and the functions that would be called by our wrapper. 

#### Netlist Format
The basic netlist we would pass to NGSpice is an array of strings (char** in C). The first line in the netlist is the of the circuit. An example of this is ".TITLE Simple Resistor Circuit". The last line of the netlist is just ".end". The rest of the lines of the netlist are each a component of the circuit. In each line is an element name, the nodes its connected to, and any parameter values. 

The first part of the line is the element name. The first letter of the element name specifies the type of component, while the rest make up the unique identifier of the component. For example, a resistor could be R1, ROUT, Rin, etc.

The second part of the line are the nodes the elements are connected to. A node name is an arbitrary string, case insensitive, that does not start with a number. There must be one string that is named "0" that is used as the ground node. For most "classic" analog components, two nodes are specified.

The third part of the line is the parameter value. This is used to specify the resistance, capacitance, etc. SI prefixes can be used to specify sizes. For example, 1M is converted to 1,000,000 and 1u is converted to 0.000001. 

Below is a brief list of the components that will likely be useful for a simple analog simulation implementation. There are other types of components that we could also implement, however they require more specific models to simulate different type of that component. For example, for a BJT transisitor, there are different models for BJTs made by different manufacturers. They have different characteristics that makes them behave differently when being simulated. 

| Code  |   Model Type   |
| :---: | :------------: |
|   I   | Current Source |
|   V   | Voltage Source |
|   R   |    Resistor    |
|   C   |   Capacitor    |
|   L   |    Inductor    |

#### Simulation Commands
There are seven types of analysis in NGSpice, however we likely will only need to use three of them (at least at first). The simulation types we will likely want to support are DC Analysis, AC Small-Signal Analysis, and Transient Analysis.

DC Analysis is used to get the DC Operating Point and to perform a DC Sweep of a system. For DC Analysis, all time dependent components (such as capacitors and inductors) are taken as time -> infinity. This opens capacitors and closes inductors. The SPICE than solves the circuit with the time independent components. A DC Sweep is the same thing, however this is performed across a range of DC values to find the response at different DC levels. 

AC Small-Signal Analysis is sued to determine the frequency response over a given range of frequencies. This depends on the time dependent components. The main output for this kind of simulation is a transfer function of gain across the given range of frequencies. 

Transient Analysis is used to calculate the output of the circuit as a function of time. For example, we could make a simple RC circuit and then see how long it takes the capacitor to charge.

#### Struct Formats
In order to allow use of its shared library, NGSpice defines certain structs that it used to transfer data into and out of a simulation. This is a brief overview of some of the structs used.

The vector_info struct is a basic data carrying structure to return the data when the client calls the ngGet_Vec_Info function on a given vector name. It contains the real, complex, and length along with the basic name data. 

Two struct types that are often used together are vecinfo and vecinfoall. vecinfoall is used to return the data from a plotting call. It contains some basic information about the plots, as well as an array of vecinfo that contain the data in the plot. Each vecinfo struct contains some basic information about the vector, as well as a pointer to the actual vector that contains the data.

The last two structs are similar in relationship to the vecinfo and vecinfoall ones above. vecvaluesll contains some basic information about itself, as well as an array of vecvalues. Each vecvalue contains a name, a real value, an imaginary value, as well as some other basic information. They are used to return new data points of an already existing plot.

These strucures will be used by our wrapper to communicate with the actual library. That wrapper will need to translate these structs into formats that we could then return to the typescript application. 

#### Shared Library Functions
What follows is a brief overview of some of the different functions that would be used in our wrapper to implement the NGSpice shared library. They extensively use callback functions, so our implementation will need to provide update and notification functions that we can pass as callback functions, in order to respond to completed simulations, send output, and read errors. 

ngSpice_Init is the function that initializes the simulator. This function also takes as parameters mulitple callback functions in order to process output. ngSpice_Circ is used to input the netlist. It takes as input a char** that describes the circuit line by line. ngSpice_Command is used to add components and start a simulation. ngSpice_AllPlots returns an array of the plots that were generated. 
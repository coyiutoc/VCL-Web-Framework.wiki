## Condition Identifiers

A set of identifiers fully defines a unique condition.

### **Base Experiment** (`base`)

Defines the underlying procedural logic of the experiment.
- JND
- Stevens
- Equalizer
- Estimator

### **Trial Structure** (`trial_structure`)

The trial structure represents the range or pattern of correlation values, and define a set of constants for each subcondition. It usually has its own excel sheet located in its respective `base` excel. For example, JND.xls has a sheet named Foundational, and a sheet named Design.

The two main types of patterns are Design or Foundational.
- Foundational : 17 subconditions, baseCorrelation is in range of [0.0, 0.9] in 0.1 increments.
- Design       : 15 subconditions, grouped into five sets with baseCorrelation values set at 0.3, 0.6, 0.9.

### **Balancing** (`balancing`)

How subconditions in a given condition get ordered.
- Randomized
- Latin Square
- Latin Square Group
- Stevens
- Bidirectional Latin Square
- Linear

### **Condition** (`condition`)

Any given condition will always have a base, trial structure, and balancing. However, they will also have a set of variables that manipulate different aspects of the distribution, graphical properties of the visualization, and non-graphical properties such as having a custom instruction set. In the current excel sheets, they can be located by going to their respective `base` excel and opening the sheet with the corresponding `condition` name. For example, `distractor_rainbow` is located in the JND.xls, and has a sheet called distractor_rainbow. 

Below are some properties that can be manipulated by a condition:
* Plot type: 
   * Scatter
   * Strip
* Distribution type: 
   * Gaussian
   * Uniform
* Number of distributions _on a single plot_: 
   * Single
   * Multiple (i.e distractor)
* Graphical Properties of the Distribution:
   * Some examples if `plot type = scatter`:
      * Point shape: circle, diamond, triangle
      * Point color
      * Point size
   * Some examples if `plot type = strip`:
      * Line length
      * Line width
* Graphical Properties _not to do with the Distribution_:
   * Axis color, ticks
   * Background color
   * Text color
* Custom Instructions

## Potential Workflow

1) GUI/Routing - should define identifiers for the condition that can be passed on to the rest of the program. This is likely something the end-user will have to manually define. For example, the `distractor_rainbow` condition would have identifiers:
```
base = "JND";
trial_structure = "design";
balancing = "random";
condition = "distractor_rainbow";
```
2) Prepare data
   * Extract dataset
     * Base set: Extract base constants from the excel sheets given `base` and `trial_structure`
     * Condition set: Extract condition specific variables from excel sheets given `base` and `condition` name
     * Merge Base and Condition sets together, and **override** a base variable if a the condition set has a variable of the same name (precedence goes to the condition variables if there are any repeats between the two).
   * Balance the dataset given `balancing` type
3) Instantiate a model experimental object given the `base` type, and save the dataset into this object.
4) Pass model experimental object to JsPsych timeline of corresponding `base` type. The timeline will be responsible for executing the experiment and contains all procedural logic. Example timeline:
   * Run custom instructions specified by the `condition`
   * Run practice trials - perform and display exclusion values (exclusion criteria is dependent on `base` type). 
   * Run test trials
     * Load constants for that given trial
     * Compute all distributions depending on `condition` distribution type
     * **Pass all trial constants (that are graphics related) and distributions to D3 code that will plot the visualizations**
   * Aggregate data + allow experimenter to export data

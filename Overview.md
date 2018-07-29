The existing VCL Correlation Java codebase is in the process of being migrated to function as a web application.
This wiki is meant to serve as documentation for the steps involved in the migration. 

## Tech Stack

### Node.js
Currently, the application runs as a Node.js application. Although the bulk of the code runs on the client side due to the nature of jsPsych, we can take advantage of npm modules that come with Node applications. For example, the application is using npm module `latinSquare` for balancing the order of subconditions. 

### Javascript Libraries

The two libraries primarily used are:
* [jsPsych](https://www.jspsych.org/) : library designed for running psychological experiments in the browser.
  * jsPsych is a highly convenient library due to its extensive collection of 'plugins' - essentially, a plugin defines a type of task within the experiment, and greatly streamlines the code needed to display stimuli and process data. To get yourself familiar with jsPsych, [this tutorial](https://www.jspsych.org/tutorials/rt-task/) is highly recommended.
* [D3](https://d3js.org/) : powerful visualization library, and will primarily be used for stimuli generation.
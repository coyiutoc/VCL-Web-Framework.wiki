The existing VCL Correlation Java codebase is in the process of being migrated to function as a web application.
This wiki is meant to serve as documentation for the steps involved in the migration. 

## Tech Stack

### >> Node.js
Currently, the application runs as a Node.js application. Although the bulk of the code runs on the client side due to the nature of jsPsych, we can take advantage of npm modules that come with Node applications. For example, the application is using npm module `latinSquare` for balancing the order of subconditions. 

### >> Javascript Libraries

The two libraries primarily used are:
* [jsPsych v6.0.3](https://www.jspsych.org/) : library designed for running psychological experiments in the browser.
  * jsPsych is a highly convenient library due to its extensive collection of 'plugins' - essentially, a plugin defines a type of task within the experiment, and greatly streamlines the code needed to display stimuli and process data.
  * Note - manually added fix from [here](https://github.com/jspsych/jsPsych/issues/532#issuecomment-394291029) for external-html plugin. If updating version, v6.0.4 also has the fix, so there should be no issues. 
* [D3 v4](https://d3js.org/) : powerful visualization library, and will primarily be used for stimuli generation.

## Tutorials and Resources
* [JsPsych RT tutorial](https://www.jspsych.org/tutorials/rt-task/) : highly recommended to get an overview of the JsPsych timeline structure and how to construct objects using plugins. 
* [Setting up a Node app with JsPsych](https://github.com/Tuuleh/jsPsychBackendStart) : this was used to build the server-side logic of the application.
* [Getting NPM modules to run client side](https://medium.com/jeremy-keeshin/hello-world-for-javascript-with-npm-modules-in-the-browser-6020f82d1072) : how to package NPM modules so that their functions are accessible client-side. 
* [D3 example of a scatter plot](http://bl.ocks.org/bunkat/2595950) : example of a simple scatter plot using D3.
* [D3 tutorial for scatter plots](http://dataforradicals.com/2017/03/20/the-absurdly-illustrated-guide-to-your-first-d3-scatterplot/)
* [Fumeng's Correlation Experiment](https://github.com/TuftsVALT/ranking-correlation/tree/master/experiment) : another lab who ran identical correlation experiments, but with a different tech stack. 
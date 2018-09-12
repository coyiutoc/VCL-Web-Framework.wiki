The tentative project structure within `VCL_POC/public` looks like this: 

```
+ scripts
  + experiments
     - jnd.js
     - stevens.js
  + timelines
     - jnd_timeline.js
     - stevens_timeline.js
  + helpers
     - experiment_helpers.js
  + generators
     - foundational_data_generator.js
     - gaussian_distribution_generator.js
     - latin_square_generator.js
+ styles
+ views
  + jnd
    - jnd_experiment_scatter.html
    - jnd_experiment_strip.html
    - jnd_trial_display.html
  + stevens
    - stevens_experiment.html
    - stevens_trial_display.html
  - index.html
```

To breakdown what these files are involved in and how they interact with each other:
* SCRIPTS:
  * `scripts/timelines/`
    * Contains js files for all the timeline logic of a given experiment.
    * The JsPsych trial object within this timeline will render `jnd_trial_display.html` and `stevens_trial_display.html` to display the stimuli graphs. 
  * `scripts/experiments/jnd.js` and `scripts/experiments/stevens.js`
    * Acts as the "model" class for their respective experiments. 
    * Contains all of the logic involved in running a trial (i.e calculates values needed for distribution generation, computes new R values depending on previous trial input etc.). 
    * Handles data saving, aggregation and export. 
    * Contains the D3-specific code for rendering graphs depending on graph type (i.e scatter, strip).
  * `scripts/helpers/` and `scripts/generators` files
    * Contains helper methods used across all experiment types. 
* HTML:
  * `views/jnd/jnd_experiment.html` and `views/stevens/stevens_experiment.html`
    * Will run the timelines for their respective experiments. 
  * `views/jnd/jnd_trial_display.html` and `views/stevens/stevens_trial_display.html`
    * D3 graphs will be loaded and displayed here. 

The tentative project structure within `VCL_POC/public` looks like this: 

```
+ scripts
  + experiments
     - jnd.js
     - stevens.js
  - experiment_helpers.js
  - foundational_data_generator.js
  - gaussian_distribution_generator.js
  - latin_square_generator.js
+ styles
+ views
  + jnd
    - jnd_experiment.html
    - jnd_trial_display.html
  + stevens
    - stevens_experiment.html
    - stevens_trial_display.html
  - index.html
```

To breakdown what these files are involved in and how they interact with each other:
* `views/jnd/jnd_experiment.html` and `views/stevens/stevens_experiment.html`
  * Contain the JsPsych timelines for their respective experiments. 
  * The trial object will render `jnd_trial_display.html` and `stevens_trial_display.html` to display the stimuli graphs. 
* `views/jnd/jnd_trial_display.html` and `views/stevens/stevens_trial_display.html`
  * Contain the D3 code used to generate the graphs. 
  * Uses the distributions generated from the `_experiment.html` files. 
* `scripts/experiments/jnd.js` and `scripts/experiments/stevens.js`
  * Acts as the "model" class for their respective experiments. 
  * Contains all of the logic involved in running a trial (i.e calculates values needed for distribution generation, computes new R values depending on previous trial input). 
  * Handle data saving, aggregation and export. 
* `scripts/experiment_helpers.js` and `scripts/____generator.js` files
  * Contains helper methods used across all experiment types. 
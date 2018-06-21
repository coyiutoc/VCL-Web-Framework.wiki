This is a brief explanation on the structure of the JND POC and how the experiment can be created using the libraries below.

## Javascript Libraries

The two libraries primarily used are:
- [jsPsych](https://www.jspsych.org/) : library designed for running psychological experiments in the browser.
- [D3](https://d3js.org/) : powerful visualization library, and will primarily be used for stimuli generation.

## Structuring the Experiment using JsPsych
jsPsych is a highly convenient library due to its extensive collection of 'plugins' - essentially, a plugin defines a type of task within the experiment, and greatly streamlines the code needed to display stimuli and process data. To get yourself familiar with jsPsych, [this tutorial](https://www.jspsych.org/tutorials/rt-task/) is highly recommended.

The general gist of utilizing jsPsych is that we will create individual javascript objects representing different 'pages' of the experiment. For example, there will be an object for the 'welcome' page, and an object for 'displaying' the JND graphs. Each of these objects must use a jsPsych plugin, and is defined through the `type` parameter. For example, this is the object for my ready page, where I use the `html-keyboard-response` plugin:

```javascript
    var ready = {
      type: 'html-keyboard-response',
      stimulus: "<div align = 'center'> <font size = 20><p>Ready?<p>" + "<p><b>Press any key to begin.</b></p></font></div>",
      data: {type: 'instruction'}
    }
```
Each object must be pushed onto the timeline variable - this variable is essentially an array of all your code blocks, and will execute those objects in that order. So to push my `ready` block, and tell jsPsych to initialize the experiment, I would have:

```javascript
    timeline.push(ready);

    jsPsych.init({
        timeline: timeline,
    });
```
So in my JND experiment, my timeline would be:
```
- Welcome page
- Instructions page
- For an x number of times, do {
    JND stimuli page
    Feedback page
  }
```

## Anatomy of the JND Object
For the object representing the display of the 2 JND graphs, I utilize a jsPsych plugin that I created, `external-html-keyboard-response`, which essentially will render the graphs in a separate page and detect keyboard input. 

I chose to load these graphs in a separate HTML as D3 utilizes DOM manipulation to display visualizations - it therefore becomes tricky to embed D3 code into the same .html used for rendering the other welcome, instruction, and feedback pages (though I am certainly open to other suggestions for getting around this!). 

Here is a skeleton of my JND object:
```javascript
  var jnd = {
      type:'external-html-keyboard-response',
      url: localhost + "/jnd_trial_display.html",
      choices:['z', 'm'], 
      execute_script: true,
      response_ends_trial: true,
      on_start: function(){ 

        if (is_first_trial) { calculate adjusted correlation }
        else { calculate next adjusted correlation based on previous trial }

        generate distribution of base correlation
        generate distribution of adjusted correlation

        randomize position of the base correlation graph and adjusted correlation graph

      },
      on_finish: function(){ 

        isCorrect = determine if keypress was correct
        save isCorrect to the data object

      } 
    };
```
Some explanation to the jsPsych variables used in the jnd object:
- `type` : the name of the plugin the object uses
- `url` : what url to go to for viewing the JND stimuli
- `choices` : the valid responses to the JND stimuli - either left graph is more correlated ('z') or right graph ('m') is more correlated
- `execute_script` : we want the script inside jnd_trial_display.html to execute
- `response_ends_trial` : this trial will move onto the next page after a response
- `on_start` : execute this code before commencing the trial
- `on_finish` : execute this code after the trial finishes
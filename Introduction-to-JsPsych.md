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
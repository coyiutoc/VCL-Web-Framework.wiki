## Overview of the JsPsych Timeline
By definition, an experiment operates in a very sequential fashion. For example, we first explain how to perform the task, let the participant perform some practice trials, then run the actual test trials. So a timeline would look something like this: 

```
- Welcome page
- Instructions page
- Run practice trials
- Stop page
- Run test trials
```

JsPsych modularizes this process in the form of their `timeline` object. Essentially, we want to "push" each of these events onto the timeline, which will be displayed in sequential order. 

To do so, we create individual javascript objects representing different 'pages', or types of trials of our experiment. For example, there will be an object for the 'welcome' page, and an object for 'displaying' the JND graphs. Each of these objects must use a jsPsych plugin, and is defined through the `type` parameter. For example, this is the object for my ready page, where I use the `html-keyboard-response` plugin:

```javascript
    var ready = {
      type: 'html-keyboard-response',
      stimulus: "<div align = 'center'> <font size = 20><p>Ready?<p>" + "<p><b>Press any key to begin.</b></p></font></div>",
      data: {type: 'instruction'}
    }
```
For more information on plugins, visit [here](https://github.com/coyiutoc/VCL_Correlation_POC/wiki/Plugins) and the [JsPsych documentation](https://www.jspsych.org/plugins/overview/). 

Each object must be pushed onto the timeline variable - this variable is essentially an array of all your code blocks, and will execute those objects in that order. So to push my `ready` block, and tell jsPsych to initialize the experiment, I would have:

```javascript
    timeline.push(ready);

    jsPsych.init({
        timeline: timeline,
    });
```
Note that the timeline will execute each trial in sequential order. For example, if I do:
```
timeline.push(ready);
timeline.push(jnd_trial);
````
JsPsych will first display the ready page, then execute the jnd trial. 

## General Steps on Creating the Timeline

### 1. Create a JsPsych object representing one 'page' or type of trial in the timeline. 
I consider 'page' objects to be those that simply display information and are not necessarily collecting any data. For example, 'page' objects in the JND experiment would be the welcome, instruction and ready displays - to progress through these, the user has to simply press any keyboard button. 

'Trial' objects are more complicated, and contain the core logic to the experiment. For example, a jnd trial object contains all necessary variables we need to keep track of, generates the distributions for each of the graphs, and is capable of determining whether the user has inputted the correct response or not.  

### 2. Push that object onto the timeline. 
`timeline.push([object name])`;
### 3. Initialize the experiment.
```
jsPsych.init({
        timeline: timeline
});
```
To view a full timeline with its accompanying objects, the files `public/scripts/timelines/jnd_timeline.js` and `public/scripts/timelines/stevens_timeline.js` both contain all the timeline logic for their respective experiments. 

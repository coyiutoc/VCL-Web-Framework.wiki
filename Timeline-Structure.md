## The JsPsych Timeline
By definition, an experiment operates in a very sequential fashion. For example, we first explain how to perform the task, let the participant perform some practice trials, then run the actual test trials. Here is the timeline of the JND experiment:

```
- Welcome page
- Instructions page
- For an x number of times, do {
    JND practice stimuli page
    Feedback page
  }
- Stop page
- For an x number of times, do {
    JND test stimuli page
    Feedback page
  }
- End page
```

JsPsych modularizes this process in the form of their `timeline` object. Essentially, we want to "push" each of these events onto the timeline, which will be displayed in sequential order. 

To do so, we create individual javascript objects representing different 'pages' of the experiment. For example, there will be an object for the 'welcome' page, and an object for 'displaying' the JND graphs. Each of these objects must use a jsPsych plugin, and is defined through the `type` parameter. For example, this is the object for my ready page, where I use the `html-keyboard-response` plugin:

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
## General Steps on Structuring the Timeline

### 1. Create a JsPsych object representing one 'page' in the timeline. 
- Note that it MUST have the key "type" defined to indicate what plugin it is using.
- Depending on what plugin is being used, additional parameters may need to be defined.
### 2. Push that object onto the timeline. 
`timeline.push([object name])`;
### 3. Initialize the experiment.
```
jsPsych.init({
        timeline: timeline
});
```
 
In the code, I have set up the timeline to exist within `public/views/jnd_experiment.html` and `public/views/stevens_experiment.html`. 

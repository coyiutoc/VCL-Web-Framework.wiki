## Overview of JsPsych Plugins

Plugins are JsPsych's way of defining a specific task - for example, one type of plugin will display HTML and take in a keyboard response to end the trial. JsPsych already has an extensive library of [plugins](https://www.jspsych.org/plugins/overview/), but it also allows you the freedom to create your own as well. 

As mentioned in the [timeline wiki page](https://github.com/coyiutoc/VCL_Correlation_POC/wiki/Timeline-Structure), the timeline requires objects that are defined by a specific plugin. Let us use the ready page as an example - the  page is simply responsible for displaying the defined HTML, and will change to the next page or object on the timeline upon any key input. 

```
var ready = {
      type: 'html-keyboard-response',
      stimulus: "<div align = 'center'> <font size = 20><p>Ready?<p>" + "<p><b>Press any key to begin.</b></p></font></div>",
      data: {type: 'instruction'}
}
```
- `type` : defines the name of the plugin.
- `stimulus` : the HTML to be displayed on the screen.
- `data` : what data we want to be associated with this object. In this case, I want this ready object to have a data variable called "type" whose value is "instruction". 

The object is not restricted to use solely the "type", "stimulus" and "data" variables - JsPsych also provides additional functions that can be used on any object supported by the plugin. Some notable ones are:
- `on_start: function(){ .... }` : will execute the function prior to running the object in the timeline. This is helpful when we are trying to set up our constants for that trial and generate distributions for the graphs. 
- `on_finish: function(){ .... }` : will execute once the object is done running in the timeline. This is helpful when we are determining whether the user input was correct or not. 

More examples of these callback functions can be seen [here](https://www.jspsych.org/overview/callbacks/). 
This is a running list of the custom JsPsych plugins created for the project. 

## external-html-keyboard-response

This is the primary plugin used for rendering a separate HTML page containing the D3 code. Essentially, for JND and Stevens, the app will render this page repeatedly each trial, but the distributions used by the D3 code will change as dictated by the trial logic code in `scripts/experiments`. 

Parameters for this plugin:
* `url` : {string} the url of the html file to be rendered. 
* `choices` : {char array} an array of characters representing valid keyboard input.
* `execute_script` : {boolean} whether any scripts in the url should be executed.
* `response_ends_trial` : {boolean} whether a keyboard input ends the trial. 

Example pseudocode of the jnd trial object that uses this plugin:
```
var trial = {
    type:'external-html-keyboard-response',
    url: localhost + "/jnd_trial",
    choices:['z', 'm'] 
    execute_script: true,
    response_ends_trial: true,
    data: function(){
      return JND.get_trial_variables(); 
    },
    on_start: function(trial){ 

      Set the constants to be used depending on sub condition index

      Calculate the adjusted correlation

      Save this trial's data (constants, and new adjusted correlation)

      Generate the base distribution and adjusted correlation distribution

      Randomize position of the base and adjusted graphs

      Set up D3 variables for plotting
 
    },
    on_finish: function(data){ 
      Check if user input was correct
      Save the user input
    } 
  };
```
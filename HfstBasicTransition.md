# class HfstBasicTransition

A transition class that consists of a target state, input and output symbols and a a tropical weight.

## __init__(self, state, input, output, weight)

Create an HfstBasicTransition leading to target state \a state with input symbol \a input, output symbol \a output and weight \a weight.
@param state Number of the target state.
@param input The input string.
@param output The output string.
@param weight The weight.
@throws EmptyStringException

 <nowiki>
    
    transition = hfst.HfstBasicTransition(1, 'foo', 'bar', 0.5)
        
</nowiki>


## get_input_symbol(self)

Get the input symbol of the transition.


## get_output_symbol(self)

Get the output symbol of the transition.


## get_target_state(self)

Get number of the target state of the transition.


## get_weight(self)

Get the weight of the transition.


## set_weight(self, weight)

Set the weight of the transition to \a weight.
@param weight The weight.


## __str__(self)

A string representation of the transition.

@return "target_state input_symbol output_symbol, weight"


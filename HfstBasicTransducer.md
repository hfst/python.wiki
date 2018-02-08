  * [[class HfstBasicTransducer|HfstBasicTransducer#class-hfstbasictransducer]]
    * [[longest_path_size (self)|HfstBasicTransducer#longest_path_size-self]]
    * [[is_infinitely_ambiguous (self)|HfstBasicTransducer#is_infinitely_ambiguous-self]]
    * [[is_lookup_infinitely_ambiguous (self, str)|HfstBasicTransducer#is_lookup_infinitely_ambiguous-self-str]]
    * [[lookup (self, input, **kwargs)|HfstBasicTransducer#lookup-self-input-kwargs]]
    * [[add_state (self)|HfstBasicTransducer#add_state-self]]
    * [[add_state (self, state)|HfstBasicTransducer#add_state-self-state]]
    * [[states (self)|HfstBasicTransducer#states-self]]
    * [[states_and_transitions (self)|HfstBasicTransducer#states_and_transitions-self]]
    * [[add_symbol_to_alphabet (self, symbol)|HfstBasicTransducer#add_symbol_to_alphabet-self-symbol]]
    * [[add_symbols_to_alphabet (self, symbols)|HfstBasicTransducer#add_symbols_to_alphabet-self-symbols]]
    * [[add_transition (self, state, transition, add_symbols_to_alphabet=True)|HfstBasicTransducer#add_transition-self-state-transition-add_symbols_to_alphabettrue]]
    * [[add_transition (self, source, target, input, output, weight=0)|HfstBasicTransducer#add_transition-self-source-target-input-output-weight0]]
    * [[remove_transition (self, s, transition, remove_symbols_from_alphabet=False)|HfstBasicTransducer#remove_transition-self-s-transition-remove_symbols_from_alphabetfalse]]
    * [[disjunct (self, stringpairpath, weight)|HfstBasicTransducer#disjunct-self-stringpairpath-weight]]
    * [[get_alphabet (self)|HfstBasicTransducer#get_alphabet-self]]
    * [[get_final_weight (self, state)|HfstBasicTransducer#get_final_weight-self-state]]
    * [[get_max_state (self)|HfstBasicTransducer#get_max_state-self]]
    * [[harmonize (self, another)|HfstBasicTransducer#harmonize-self-another]]
    * [[\_\_init\_\_ (self)|HfstBasicTransducer#\_\_init\_\_-self]]
    * [[\_\_init\_\_ (self, transducer)|HfstBasicTransducer#\_\_init\_\_-self-transducer]]
    * [[read_prolog(f, linecount)|HfstBasicTransducer#read_prologf-linecount]]
    * [[write_prolog (self, f, name, write_weights=True)|HfstBasicTransducer#write_prolog-self-f-name-write_weightstrue]]
    * [[write_xfst (self, f, write_weights=True)|HfstBasicTransducer#write_xfst-self-f-write_weightstrue]]
    * [[read_att(f, epsilon_symbol, linecount)|HfstBasicTransducer#read_attf-epsilon_symbol-linecount]]
    * [[write_att (self, f, bool write_weights=True)|HfstBasicTransducer#write_att-self-f-bool-write_weightstrue]]
    * [[insert_freely (self, symbol_pair, weight)|HfstBasicTransducer#insert_freely-self-symbol_pair-weight]]
    * [[insert_freely (self, transducer)|HfstBasicTransducer#insert_freely-self-transducer]]
    * [[is_final_state (self, state)|HfstBasicTransducer#is_final_state-self-state]]
    * [[transitions (self, state)|HfstBasicTransducer#transitions-self-state]]
    * [[prune_alphabet (self)|HfstBasicTransducer#prune_alphabet-self]]
    * [[symbols_used (self)|HfstBasicTransducer#symbols_used-self]]
    * [[get_transition_pairs (self)|HfstBasicTransducer#get_transition_pairs-self]]
    * [[remove_symbol_from_alphabet (self, symbol)|HfstBasicTransducer#remove_symbol_from_alphabet-self-symbol]]
    * [[remove_symbols_from_alphabet (self, symbols)|HfstBasicTransducer#remove_symbols_from_alphabet-self-symbols]]
    * [[set_final_weight (self, state, weight)|HfstBasicTransducer#set_final_weight-self-state-weight]]
    * [[remove_final_weight (self, state)|HfstBasicTransducer#remove_final_weight-self-state]]
    * [[sort_arcs (self)|HfstBasicTransducer#sort_arcs-self]]
    * [[substitute (self, s, S=None, **kwargs)|HfstBasicTransducer#substitute-self-s-snone-kwargs]]
    * [[enumerate (self)|HfstBasicTransducer#enumerate-self]]
    * [[str (self)|HfstBasicTransducer#str-self]]


## class HfstBasicTransducer

A simple transducer class with tropical weights.

An example of creating an HfstBasicTransducer `[foo:bar baz:baz]`
with weight 0.4 from scratch:

 <nowiki>
    
     # Create an empty transducer
     # The transducer has initially one start state (number zero)
     # that is not final
     fsm = hfst.HfstBasicTransducer()
     # Add two states to the transducer
     fsm.add_state(1)
     fsm.add_state(2)
     # Create a transition [foo:bar] leading to state 1 with weight 0.1
     tr = hfst.HfstBasicTransition(1, 'foo', 'bar', 0.1)
     # and add it to state zero
     fsm.add_transition(0, tr)
     # Add a transition [baz:baz] with weight 0 from state 1 to state 2
     fsm.add_transition(1, hfst.HfstBasicTransition(2, 'baz', 'baz', 0.0))
     # Set state 2 as final with weight 0.3
     fsm.set_final_weight(2, 0.3)
    
</nowiki>

An example of iterating through the states and transitions of the above transducer
when printing them in AT&T format to standard output:

 <nowiki>
    
     # Go through all states
     for state, arcs in enumerate(fsm):
       for arc in arcs:
         print('%i ' % (state), end='')
         print(arc)
       if fsm.is_final_state(state):
         print('%i %f' % (state, fsm.get_final_weight(state)) )
    
</nowiki>

TODO: DOCUMENT:

  * static HfstBasicTransducer intersect(HfstBasicTransducer & graph1, HfstBasicTransducer & graph2);
  * HfstBasicTransducer &complete();
  * std::vector<std::set<HfstState> > topsort(SortDistance dist) const;
  * std::vector<unsigned int> path_sizes();
  * bool is_lookup_infinitely_ambiguous(const HfstOneLevelPath & s);
  * bool is_lookup_infinitely_ambiguous(const StringVector & s);
  * void insert_transducer(HfstState state1, HfstState state2, const HfstBasicTransducer & graph);



---

### longest_path_size (self)

The length of the longest path in transducer.

Length of a path means number of arcs on that path.


---

### is_infinitely_ambiguous (self)

Whether the transducer is infinitely ambiguous.

A transducer is infinitely ambiguous if there exists an input that will yield infinitely many results,
i.e. there are input epsilon loops that are traversed with that input.


---

### is_lookup_infinitely_ambiguous (self, str)

Whether the transducer is infinitely ambiguous with input `str`.

#### Parameters:

  * `str` The input.

A transducer is infinitely ambiguous with a given input if the input yields infinitely many results, i.e. there are
input epsilon loops that are traversed with the input.


---

### lookup (self, input, **kwargs)

#### Parameters:

  * `str` A list/tuple of strings to look up.
  * `kwargs` max_epsilon_loops=-1, max_weight=None, obey_flags=False
  * `max_epsilon_loops` How many times epsilon input loops are followed. Defaults to -1, i.e. infinitely.
  * `max_weight` What is the maximum weight of a result allowed. Defaults to None, i.e. infinity.
  * `obey_flags` Whether flag diacritic constraints are obeyed. Defaults to False.


---

### add_state (self)

Add a new state to this transducer and return its number.

#### Returns: 

The next (smallest) free state number.


---

### add_state (self, state)

Add a state `s` to this graph.

#### Parameters:

  * `state` The number of the state to be added.

#### Returns: 

The state `state`.

 If the state already exists, it is not added again.
 All states with state number smaller than `s` are also
 added to the transducer if they did not exist before.


---

### states (self)

The states of the transducer

#### Returns: 

A tuple of state numbers.

#### Examples:

 <nowiki>
    
    for state in fsm.states():
    for arc in fsm.transitions(state):
        print('%i ' % (state), end='')
        print(arc)
    if fsm.is_final_state(state):
       print('%i %f' % (state, fsm.get_final_weight(state)) )
        
</nowiki>


---

### states_and_transitions (self)

The states and transitions of the transducer.

#### Returns: 

A tuple of tuples of HfstBasicTransitions.

#### See also: 

  * hfst.HfstBasicTransducer.\_\_enumerate\_\_


---

### add_symbol_to_alphabet (self, symbol)

Explicitly add `symbol` to the alphabet of the graph.

Note: Usually the user does not have to take care of the alphabet of a graph. This function can be useful in some special cases.

Parameters:

  * `symbol` The string to be added.


---

### add_symbols_to_alphabet (self, symbols)

Explicitly add `symbols` to the alphabet of the graph.

Note: Usually the user does not have to take care of the alphabet of a graph. This function can be useful in some special cases.

Parameters:

  * `symbols` A tuple of strings to be added.


---

### add_transition (self, state, transition, add_symbols_to_alphabet=True)

Add a transition `transition` to state `state,` `add_symbols_to_alphabet` defines whether the transition symbols are added to the alphabet.

Parameters:

  * `state` The number of the state where the transition is added. If it does not exist, it is created.
  * `transition` A hfst.HfstBasicTransition that is added to `state`.
  * `add_symbols_to_alphabet` Whether the transition symbols are added to the alphabet of the transducer. (In special cases this is not wanted.)

Note: Adding transitions during iteration (e.g. with #transitions) will invalidate the iteration. Iteration of states (e.g. with #states) is possible.

See also: #remove_transition


---

### add_transition (self, source, target, input, output, weight=0)

Add a transition from state `source` to state `target` with input symbol `input,` output symbol `output` and weight `weight`.

Parameters:

  * `source` The number of the state where the transition is added. If it does not exist, it is created.
  * `target` The number of the state where the transition leads. If it does not exist, it is created. (?)
  * `input` The input symbol of the transition.
  * `output` The output symbol of the transition.
  * `weight` The weight of the transition.

Note: Adding transitions during iteration (e.g. with #transitions) will invalidate the iteration. Iteration of states (e.g. with #states) is possible.

See also: #remove_transition


---

### remove_transition (self, s, transition, remove_symbols_from_alphabet=False)

Remove all transitions equivalent to `transition` from state `s`.

Parameters:

  * `s` The state which `transition` belongs to.
  * `transition` A transition which is compared with all transitions of state `state,` ignoring the weights. It a transition is equivalent to `transition,` it is removed from the transducer.
  * `remove_symbols_from_alphabet` Remove such symbols from transducer alphabet that no longer occur in its transitions (as a result of transition removal).

Note: Removing transitions during iteration (e.g. with #transitions) will invalidate the iteration. Iteration of states (e.g. with #states) is possible.

See also: #add_transition

An example of allowing transition input and output symbols to be swapped with weight 0.5 and stay as they are with weight 0.3:

 <nowiki>
    
    X = hfst.regex("a:A | b:B c:C")
    B = hfst.HfstBasicTransducer(X)
    print(B)
    
    for state in B.states():
        arcs_to_be_removed=[]
        arcs_to_be_added=[]
        for arc in B.transitions(state):
            tostate = arc.get_target_state()
            insym = arc.get_input_symbol()
            outsym = arc.get_output_symbol()
            arcs_to_be_removed.append(arc)
            arcs_to_be_added.append(hfst.HfstBasicTransition(tostate, insym, outsym, 0.3))
            arcs_to_be_added.append(hfst.HfstBasicTransition(tostate, outsym, insym, 0.5))
        for arc in arcs_to_be_removed:
            B.remove_transition(state, arc)
        for arc in arcs_to_be_added:
            B.add_transition(state, arc)
    
    print(B)
        
</nowiki>

Result:

 <nowiki>
    
    0       1       b       B       0
    0       2       a       A       0
    1       2       c       C       0
    2       0
    
    0       1       b       B       0.3
    0       1       B       b       0.5
    0       2       a       A       0.3
    0       2       A       a       0.5
    1       2       c       C       0.3
    1       2       C       c       0.5
    2       0
        
</nowiki>


---

### disjunct (self, stringpairpath, weight)

Disjunct this transducer with a one-path transducer defined by consecutive string pairs in `spv` that has weight `weight`.

Precondition: This graph must be a trie where all weights are in final states, i.e. all transitions have a zero weight.

Parameters:

  * `stringpairpath`: The path to be added (a tuple of 2-tuples of strings)
  * `weight`: The weight of the path to be added

 There is no way to test whether a graph is a trie, so the use
 of this function is probably limited to fast construction of a lexicon.
 Here is an example:

 <nowiki>
    
    lexicon = hfst.HfstBasicTransducer()
    tok = hfst.HfstTokenizer()
    lexicon.disjunct(tok.tokenize('dog'), 0.3)
    lexicon.disjunct(tok.tokenize('cat'), 0.5)
    lexicon.disjunct(tok.tokenize('elephant'), 1.6)
        
</nowiki>


---

### get_alphabet (self)

The symbols in the alphabet of the transducer.

The symbols do not necessarily occur in any transitions of the transducer.
 Epsilon, unknown and identity symbols are always included in the alphabet.

Return: A tuple of strings.


---

### get_final_weight (self, state)

Get the final weight of state `state` in this transducer.

Parameters:

  * `state` The number of the state. If it does not exist, a StateIsNotFinalException is thrown.

Throws:

  * [[hfst.exceptions.StateIsNotFinalException|PackageHfstExceptions#class-stateisnotfinalexceptionhfstexception]].


---

### get_max_state (self)

Get the biggest state number in use.

Return: The biggest state number in use.


---

### harmonize (self, another)

Harmonize this transducer and `another`.

 In harmonization the unknown and identity symbols in transitions of both graphs
 are expanded according to the symbols that are previously unknown to the graph.

 For example the graphs
 
 <nowiki>
    
    [a:b ?:?]
    [c:d ? ?:c]
        
</nowiki>

are expanded to

 <nowiki>
    
    [ a:b [?:? | ?:c | ?:d | c:d | d:c | c:? | d:?] ]
    [ c:d [? | a | b] [?:c| a:c | b:?] ]
        
</nowiki>

when harmonized.

 The symbol '?' means hfst.UNKNOWN in either or both sides of a transition
 (transitions of type [?:x], [x:?] and [?:?]). The transition [?] means hfst.IDENTITY.

Note: This function is always called for all transducer arguments of functions that take two or more graphs as their arguments, unless otherwise said.


---

### \_\_init\_\_ (self)

Create a transducer with one initial state that has state number zero and is not a final state, i.e. create an empty transducer.

 <nowiki>
    
    tr = hfst.HfstBasicTransducer()
        
</nowiki>


---

### \_\_init\_\_ (self, transducer)

Create a transducer equivalent to `transducer`.

Parameters:

  * `transducer` The transducer to be copied (an [[HfstBasicTransducer]] or [[HfstTransducer]]).

 <nowiki>
    
    tr = hfst.regex('foo') # creates an HfstTransducer
    TR = hfst.HfstBasicTransducer(tr)
    TR2 = hfst.HfstBasicTransducer(TR)
        
</nowiki>


---

### read_prolog(f, linecount)

Read a transducer from prolog file `f`. `linecount` is incremented as lines are read (is it in python?).

Parameters:

  * `file`: A Python file where transducers are read from.
  * `linecount`: Is incremented as lines are read from file `f`.

Return: A transducer constructed by reading from file `file`.

This function is a static one.


---

### write_prolog (self, f, name, write_weights=True)

Write the transducer in prolog format to file `f.` Name the transducer `name`.

Parameters:

  * `f`: A python file where the transducer is written.
  * `name`: The name of the transducer to be written.
  * `write_weights`: Whether weights are written, defaults to True. 

---

### write_xfst (self, f, write_weights=True)

Write the transducer in xfst format to file `f`.


---

### read_att(f, epsilon_symbol, linecount)

Read a transducer in AT&T format from file `f.` `epsilon_symbol` defines the symbol used for epsilon, `linecount` is incremented as lines are read.
Return: A transducer constructed by reading from file `file`.
This function is a static one.


---

### write_att (self, f, bool write_weights=True)

Write this transducer in AT&T format to file `f,` `write_weights` defines whether weights are written.


---

### insert_freely (self, symbol_pair, weight)

Insert freely any number of `symbol_pair` in the transducer with weight `weight`.
  * `symbol_pair` A string pair to be inserted.
  * `weight` The weight of the inserted symbol pair.


---

### insert_freely (self, transducer)

Insert freely any number of `transducer` in this transducer.
 param transducer An HfstBasicTransducer to be inserted.


---

### is_final_state (self, state)

Whether state `state` is final.
  * `state` The state whose finality is returned.


---

### transitions (self, state)

Get the transitions of state `state` in this transducer.
 If the state does not exist, a hfst.exceptions.StateIndexOutOfBoundsException is thrown.
Return: A tuple of HfstBasicTransitions.

 <nowiki>
    
    for state in fsm.states():
    for arc in fsm.transitions(state):
        print('%i ' % (state), end='')
        print(arc)
    if fsm.is_final_state(state):
       print('%i %f' % (state, fsm.get_final_weight(state)) )
        
</nowiki>


---

### prune_alphabet (self)

Remove all symbols that do not occur in transitions of the transducer from its alphabet.
  Epsilon, unknown and identity symbols are always included in the alphabet.


---

### symbols_used (self)

Get a list of all symbols used in the transitions of this transducer.


---

### get_transition_pairs (self)

Get a list of all input/output symbol pairs used in the transitions of this transducer.


---

### remove_symbol_from_alphabet (self, symbol)

Remove symbol `symbol` from the alphabet of the graph.
  Note: Use with care, removing symbols that occur in the transitions of the graph can have unexpected results.
  * `symbol` The string to be removed.


---

### remove_symbols_from_alphabet (self, symbols)

Remove symbols `symbols` from the alphabet of the graph.
  Note: Use with care, removing symbols that occur in the transitions of the graph can have unexpected results.
  * `symbols` A tuple of strings to be removed.


---

### set_final_weight (self, state, weight)

Set the final weight of state `state` in this transducer to `weight`.
 If the state does not exist, it is created.


---

### remove_final_weight (self, state)

Remove final weight from state `state,` i.e. make it a non-final state.


---

### sort_arcs (self)

Sort the arcs of this transducer according to input and output symbols.
Return: This transducer.


---

### substitute (self, s, S=None, **kwargs)

Substitute symbols or transitions in the transducer.

  * `s` The symbol or transition to be substituted. Can also be a dictionary of substitutions, if S == None.
  * `S` The symbol, transition, a tuple of transitions or a transducer (hfst.HfstBasicTransducer) that substitutes `s`.
  * `kwargs` Arguments recognized are 'input' and 'output', their values can be False or True, True being the default.
               These arguments are valid only if `s` and `S` are strings, else they are ignored.
  * `input` Whether substitution is performed on input side, defaults to True. Valid only if `s` and `S` are strings.
  * `output` Whether substitution is performed on output side, defaults to True. Valid only if `s` and `S` are strings.

 Possible combinations of arguments and their types are:

 <nowiki>
    
    (1) substitute(str, str, input=bool, output=bool): substitute symbol with symbol on input, output or both sides of each transition in the transducer.
    (2) substitute(strpair, strpair): substitute transition with transition
    (3) substitute(strpair, strpairtuple): substitute transition with several transitions
    (4) substitute(strpair, transducer): substitute transition with a transducer
    (5) substitute(dict): perform several symbol-to-symbol substitutions
    (6) substitute(dict): perform several transition-to-transition substitutions
    
</nowiki>

Examples:

 <nowiki>
    
    (1) tr.substitute('a', 'A', input=True, output=False): substitute lowercase a:s with uppercase ones
    (2) tr.substitute(('a','b'),('A','B')): substitute transitions that map lowercase a into lowercase b with transitions that map uppercase a into uppercase b
    (3) tr.substitute(('a','b'), (('A','B'),('a','B'),('A','b'))): change either or both sides of a transition [a:b] to uppercase
    (4) tr.substitute(('a','b'), hfst.regex('[a:b]+')) change [a:b] transition into one or more consecutive [a:b] transitions
    (5) tr.substitute({'a':'A', 'b':'B', 'c':'C'}) change lowercase a, b and c into their uppercase variants
    (6) tr.substitute( {('a','a'):('A','A'), ('b','b'):('B','B'), ('c','c'):('C','C')} ): change lowercase a, b and c into their uppercase variants
    
</nowiki>

 In case (4), epsilon transitions are used to attach copies of transducer `S` between the SOURCE and TARGET state of each transition that is substituted.
 The transition itself is deleted, but its weight is copied to the epsilon transition leading from SOURCE to the initial state of `S`.
 Each final state of `S` is made non-final and an epsilon transition leading to TARGET is attached to it. The final weight is copied to the epsilon transition.



---

### \_\_enumerate\_\_ (self)

Return an enumeration of the states and transitions of the transducer.

 <nowiki>
    
    for state, arcs in enumerate(fsm):
      for arc in arcs:
        print('%i ' % (state), end='')
        print(arc)
      if fsm.is_final_state(state):
        print('%i %f' % (state, fsm.get_final_weight(state)) )
        
</nowiki>


---

### \_\_str\_\_ (self)

Return a string representation of the transducer.

 <nowiki>
    
    print(fsm)
        
</nowiki>
# hfst.xerox_rules.Rule
        
A rule that contains mapping and context and replace type (if any).

If rule is `A -> B || L _ R` , than mapping is cross product of transducers A and B,
context is pair of transducers L and R, and replType is enum REPL_UP.


## __init__(self, mapping)

Rule that performs mappings defined in \a mapping in every context.

@param mapping HfstTransducerPairVector


## __init__(self, mapping, context, type)

Rule that performs mappings defined in \a mapping in contexts \a context. \a type defines how contexts are matched.

@param mapping HfstTransducerPairVector
@param context HfstTransducerPairVector
@param type ReplType


## __init__(self, rule)

Copy Rule.

@param rule Rule


## __init__(self)

Default constructor needed for python.


## get_mapping(self)

Get mappings defined in Rule.

@return HfstTransducerPairVector 


## get_context()

Get contexts defined in Rule.

@return HfstTransducerPairVector


## get_replType()

Get replace type defined in Rule.

@return ReplaceType


## encodeFlags()

Encode flag diacritics.

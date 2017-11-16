
  * [[class HfstTokenizer|HfstTokenizer#class-hfsttokenizer]]
    * [[\_\_init\_\_ (self)|HfstTokenizer#\_\_init\_\_-self]]
    * [[add_skip_symbol (self, symbol):|HfstTokenizer#add_skip_symbol-self-symbol]]
    * [[add_multichar_symbol (self, symbol)|HfstTokenizer#add_multichar_symbol-self-symbol]]
    * [[tokenize (self, input_string)|HfstTokenizer#tokenize-self-input_string]]
    * [[tokenize_one_level (self, input_string)|HfstTokenizer#tokenize_one_level-self-input_string]]
    * [[tokenize (self, input_string, output_string)|HfstTokenizer#tokenize-self-input_string-output_string]]
    * [[tokenize_space_separated (self, str)|HfstTokenizer#tokenize_space_separated-self-str]]
    * [[check_utf8_correctness (input_string)|HfstTokenizer#check_utf8_correctness-input_string]]

---

## class HfstTokenizer

A tokenizer for creating transducers from UTF-8 strings.

 With an HfstTokenizer, it is possible to split UTF-8 strings into
 tuples of symbols which can then in turn be used to create transducers:

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_multichar_symbol('foo')
    >>> tok.add_skip_symbol('b')
    >>> tok.tokenize('foobar')
    (('foo', 'foo'), ('a', 'a'), ('r', 'r'))
    >>> tok.tokenize_one_level('foobar')
    ('foo', 'a', 'r')
    >>> tok.tokenize('foobar','barfoo')
    (('foo', 'a'), ('a', 'r'), ('r', 'foo'))
    
</nowiki>

 Strings are tokenized from left to right using longest match tokenization.

Note: The tokenizer only tokenizes utf-8 strings.
 Special symbols are not included in the tokenizer
 unless added to it. TODO: should they ???

See also: 

  * [[hfst.fst()|PackageHfst#fst-arg]]

---

### \_\_init\_\_ (self)

Create a tokenizer that recognizes utf-8 symbols.

 <nowiki>
    
    tok = hfst.HfstTokenizer()
        
</nowiki>


---

### add_skip_symbol (self, symbol):

Add a symbol to be skipped to this tokenizer.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_skip_symbol('foo')
    >>> tok.tokenize_one_level('foofofoobar')
    ('f', 'o', 'b', 'a', 'r')
        
</nowiki>

 Note that both multicharacter symbols and skip symbols are matched from left to right
 using longest match tokenization:

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_multichar_symbol('foo')
    >>> tok.add_skip_symbol('fo')
    >>> tok.tokenize_one_level('foofo')
    ('foo',)
        
</nowiki>

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_multichar_symbol('fo')
    >>> tok.add_skip_symbol('foo')
    >>> tok.tokenize_one_level('foofo')
    ('fo',)
        
</nowiki>



---

### add_multichar_symbol (self, symbol)

Add a multicharacter symbol `symbol` to this tokenizer.

 Strings are always tokenized from left to right using longest match tokenization.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_multichar_symbol('fo')
    >>> tok.add_multichar_symbol('foo')
    >>> tok.add_multichar_symbol('of')
    >>> tok.tokenize_one_level('fofoofooof')
    ('fo', 'foo', 'foo', 'of')
        
</nowiki>



---

### tokenize (self, input_string)

Tokenize the string `input_string`.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> t = tok.tokenize('foobar')
    >>> print(t)
    (('f', 'f'), ('o', 'o'), ('o', 'o'), ('b', 'b'), ('a', 'a'), ('r', 'r'))
        
</nowiki>


Return: A tuple of string pairs.


---

### tokenize_one_level (self, input_string)

Tokenize the string `input_string`.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> t = tok.tokenize_one_level('foobar')
    >>> print(t)
    ('f', 'o', 'o', 'b', 'a', 'r')
        
</nowiki>


Return: A tuple of strings.


---

### tokenize (self, input_string, output_string)

Tokenize the string pair `input_string` : `output_string`.

 If one string has more tokens than the other, epsilons will be
 inserted to the end of the tokenized string with less tokens
 so that both tokenized strings have the same number of tokens.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.add_multichar_symbol('foo')
    >>> tok.add_skip_symbol('b')
    >>> tok.tokenize('foobar','Foobar')
    (('foo', 'F'), ('a', 'o'), ('r', 'o'), ('@_EPSILON_SYMBOL_@', 'a'), ('@_EPSILON_SYMBOL_@', 'r'))
        
</nowiki>

Return: A tuple of string pairs.



---

### tokenize_space_separated (self, str)

Tokenize `str` and skip all spaces.

 <nowiki>
    
    >>> tok = hfst.HfstTokenizer()
    >>> tok.tokenize_space_separated('f o o b a r')
    (('f', 'f'), ('o', 'o'), ('o', 'o'), ('b', 'b'), ('a', 'a'), ('r', 'r'))
    >>> tok.tokenize_space_separated('foo b a r')
    (('foo', 'foo'), ('b', 'b'), ('a', 'a'), ('r', 'r'))
    >>> tok.tokenize_space_separated('f o o bar')
    (('f', 'f'), ('o', 'o'), ('o', 'o'), ('bar', 'bar'))
    >>> tok.tokenize_space_separated('foo bar')
    (('foo', 'foo'), ('bar', 'bar'))
    >>> tok.tokenize_space_separated('foobar')
    (('foobar', 'foobar'),)
        
</nowiki>

 Note that skip symbols and multicharacter symbols defined with [[add_skip_symbol|HfstTokenizer#add_skip_symbol-self-symbol]] and [[add_multichar_symbol|HfstTokenizer#add_multichar_symbol-self-symbol]]
 have no effect when tokenize_space_separated is called.

Return: A tuple of strings.


---

### check_utf8_correctness (input_string)

If `input_string` is not valid utf-8, throw an IncorrectUtf8CodingException.

 A string is non-valid if:
   - It contains one of the unsigned bytes 192, 193, 245, 246 and 247.
   - If it is not made up of sequences of one initial byte (0xxxxxxx,
     110xxxxx, 1110xxxx or 11110xxx) followed by an appropriate number
     of continuation bytes (10xxxxxx).
     -# Initial bytes 0xxxxxxx represent ASCII chars and may not be
        followed by a continuation byte.
     -# Initial bytes 110xxxxx are followed by exactly one
        continuation byte.
     -# Initial bytes 1110xxxx are followed by exactly two continuation
        bytes.
     -# Initial bytes 11110xxx are followed by exactly three
        continuation bytes.
 (For reference: http://en.wikipedia.org/wiki/UTF-8)

     <nowiki>
    
    try:
        hfst.HfstTokenizer.check_utf8_correctness('föö')
    except hfst.exceptions.IncorrectUtf8CodingException as e:
        print('FAIL')
        
</nowiki>

Throws:

  * [[hfst.exceptions.IncorrectUtf8CodingException|PackageHfstExceptions#class-incorrectutf8codingexceptionhfstexception]]

  * [[class PrologReader|PrologReader#class-prologreader]]
    * [[\_\_init\_\_ (self, f)|PrologReader#init-self-f]]
    * [[read (self)|PrologReader#read-self]]
    * [[iter (self)|PrologReader#iter-self]]
    * [[next (self)|PrologReader#next-self]]
    * [[\_\_next\_\_ (self)|PrologReader#\_\_next\_\_-self]]

---

### class PrologReader

A class for reading input in prolog text format and converting it into transducer(s).

The easiest way to create transducers from prolog files are probably the functions
[[hfst.read_prolog_transducer(f, linecount)|PackageHfst#read_prolog_transducer-f-linecount0]] and
[[hfst.read_prolog_transducer(f)|PackageHfst#read_prolog_transducer-f]].

An example that reads prolog input from file 'testfile.prolog'
and creates the corresponding transducers and prints them. If the input cannot be parsed, a message showing the
invalid line in prolog input is printed and reading is stopped.

 <nowiki>
    
    with open('testfile.prolog', 'r') as f:
        try:
            r = hfst.PrologReader(f)
            for tr in r:
                print(tr)
        except hfst.exceptions.NotValidPrologFormatException as e:
            print(e.what())
    
</nowiki>


---

### \_\_init\_\_ (self, f)

Create a PrologReader that reads input from file `f`.

#### Parameters:

  * `f` A python file.


---

### read (self)

Read next transducer.

Read next transducer description in prolog format and return a corresponding transducer.

#### Throws:

  * [[hfst.exceptions.NotValidPrologFormatException|PackageHfstExceptions#class-notvalidprologformatexceptionhfstexception]]
  * [[hfst.exceptions.EndOfStreamException|PackageHfstExceptions#class-endofstreamexceptionhfstexception]]


---

### \_\_iter\_\_ (self)

An iterator to the reader.

Needed for 'for ... in' statement.

 <nowiki>
    
    for transducer in prolog_reader:
        print(transducer)
        
</nowiki>


---

### next (self)

Return next element (for python version 2).

Needed for 'for ... in' statement.

 <nowiki>
    
    for transducer in prolog_reader:
        print(transducer)
        
</nowiki>

#### Throws:

  * StopIteration


---

### \_\_next\_\_ (self)

Return next element (for python version 3).

Needed for 'for ... in' statement.

 <nowiki>
    
    for transducer in prolog_reader:
        print(transducer)
        
</nowiki>

#### Throws:

  * StopIteration
  * [[class AttReader|AttReader#class-attreader]]
    * [[\_\_init\_\_ (self, f, epsilonstr=EPSILON)|AttReader#\_\_init\_\_-self-f-epsilonstrepsilon]]
    * [[read (self)|AttReader#read-self]]
    * [[next (self)|AttReader#next-self]]
    * [[\_\_iter\_\_ (self)|AttReader#\_\_iter\_\_-self]]
    * [[\_\_next\_\_ (self)|AttReader#\_\_next\_\_-self]]
    * [[read_prolog_transducer (f)|AttReader#read_prolog_transducer-f]]
---

### class AttReader

A class for reading input in AT&T text format and converting it into transducer(s).

The easiest way to create transducers from At&T files are probably functions:

  * [[hfst.read_att_input|PackageHfst#read_att_input-]]
  * [[hfst.read_att_string|PackageHfst#read_att_string-att]]
  * [[hfst.read_att_transducer|PackageHfst#read_att_transducer-f-epsilonstrhfstepsilon]].

An example that reads AT&T input from file 'testfile.att' where epsilon is represented as `<eps>`
and creates the corresponding transducers and prints them. If the input cannot be parsed, a message showing the
invalid line in AT&T input is printed and reading is stopped.

 <nowiki>
    
    with open('testfile.att', 'r') as f:
        try:
            r = hfst.AttReader(f, "<eps>")
            for tr in r:
                print(tr)
        except hfst.exceptions.NotValidAttFormatException as e:
            print(e.what())
    
</nowiki>

---

### \_\_init\_\_ (self, f, epsilonstr=EPSILON)

Create an AttReader that reads input from file _f_ where the epsilon is represented as _epsilonstr_.

#### Parameters:

  * _f_ A python file.
  * _epsilonstr_ How epsilon is represented in the file. By default, `@_EPSILON_SYMBOL_@` and `@0@` are both recognized.

---

### read (self)

Read next transducer.

Read next transducer description in AT&T format and return a corresponding transducer.

#### Throws:

  * [[hfst.exceptions.NotValidAttFormatException|PackageHfstExceptions#class-notvalidattformatexceptionhfstexception]]
  * [[hfst.exceptions.EndOfStreamException|PackageHfstExceptions#class-endofstreamexceptionhfstexception]]

---

### next (self)

An iterator to the reader.

Needed for 'for ... in' statement:

 <nowiki>
    
    for transducer in att_reader:
        print(transducer)
        
</nowiki>

---

### \_\_iter\_\_ (self)

Return next element (for python version 2).
Needed for 'for ... in' statement.
 <nowiki>
    
    for transducer in att_reader:
        print(transducer)
        
</nowiki>

#### Throws:

  * StopIteration

---

### \_\_next\_\_ (self)

Return next element (for python version 3).
Needed for 'for ... in' statement.
 <nowiki>
    
    for transducer in att_reader:
        print(transducer)
        
</nowiki>

#### Throws: 

  * StopIteration

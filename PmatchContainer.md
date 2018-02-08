
  * [[class PmatchContainer|PmatchContainer#class-pmatchcontainer]]
    * [[\_\_init\_\_ (self)|PmatchContainer#\_\_init\_\_-self]]
    * [[\_\_init\_\_ (self, defs)|PmatchContainer#\_\_init\_\_-self-defs]]
    * [[match (self, input, time_cutoff = 0)|PmatchContainer#match-self-input-time_cutoff--0]]
    * [[get_profiling_info (self)|PmatchContainer#get_profiling_info-self]]
    * [[set_verbose (self, b)|PmatchContainer#set_verbose-self-b]]
    * [[set_extract_tags_mode (self, b)|PmatchContainer#set_extract_tags_mode-self-b]]
    * [[set_profile (self, b)|PmatchContainer#set_profile-self-b]]

---

## class PmatchContainer

A class for performing pattern matching.

Probably the easiest way to perform pattern matching is with functions [[hfst.compile_pmatch_expression|PackageHfst#compile_pmatch_expression-expr]] and
[[hfst.compile_pmatch_file|PackageHfst#compile_pmatch_file-filename]]


---

### \_\_init\_\_ (self)

Initialize a PmatchContainer. Is this needed?


---

### \_\_init\_\_ (self, defs)

Create a PmatchContainer based on definitions `defs`.

  * `defs`: A tuple of transducers in [[HFST_OLW_TYPE|ImplementationType]] defining how pmatch is done.

See also: [[hfst.compile_pmatch_expression|PackageHfst#compile_pmatch_expression-expr]]


---

### match (self, input, time_cutoff = 0)

Match input `input`.


---

### get_profiling_info (self)

todo


---

### set_verbose (self, b)

todo


---

### set_extract_tags_mode (self, b)

todo


---

### set_profile (self, b)



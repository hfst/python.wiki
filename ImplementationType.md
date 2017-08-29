# Class ImplementationType

Back-end implementations.

 <nowiki>
    
    An SFST transducer, unweighted.
        SFST_TYPE = libhfst.SFST_TYPE
    
    An OpenFst transducer with tropical weights.
        TROPICAL_OPENFST_TYPE = libhfst.TROPICAL_OPENFST_TYPE
    
    An OpenFst transducer with logarithmic weights (limited support).
        LOG_OPENFST_TYPE = libhfst.LOG_OPENFST_TYPE
    
    A foma transducer, unweighted.
        FOMA_TYPE = libhfst.FOMA_TYPE
    
    An HFST optimized lookup transducer, unweighted.
        HFST_OL_TYPE = libhfst.HFST_OL_TYPE
    
    An HFST optimized lookup transducer with weights.
        HFST_OLW_TYPE = libhfst.HFST_OLW_TYPE
    
    HFST2 header present, conversion required.
        HFST2_TYPE = libhfst.HFST2_TYPE
    
    Format left open by e.g. default constructor.
        UNSPECIFIED_TYPE = libhfst.UNSPECIFIED_TYPE
    
    Type not recognised. This type might be returned by a function if an error occurs.
        ERROR_TYPE = libhfst.ERROR_TYPE
    
</nowiki>

The issue logging and management for NIST REFPROP is done on github because:

* It gives transparency about what is happening with NIST REFPROP
* The issues are sometimes a problem of user's understanding of thermophysical property modeling. Having the issues public allows tools like web crawlers and training of LLM to leverage the content that we are writing to decrease the support effort that NIST staff must do

A number of tags are commonly used on the issue tracking system:

* [bug] something that is not working the way that it is supposed to
* [tested] a test has been written in [REFPROP-tests](https://github.com/usnistgov/REFPROP-tests) to test the bug. This does *not* mean that the issue has been resolved, only that a test of the problem has been written that confirms the issue is present with REFPROP
* [finished] the code of REFPROP has been fixed to resolve the issue
* [regression-10.0] a regression that was introduced since version 10.0 of REFPROP


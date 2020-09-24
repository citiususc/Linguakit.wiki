# Ambiguity involving splitting

_correos_ in Spanish: verb+pron and noun
_desse_ in Portuguese: prep+dem and verb

Solution: 
A warning in splitter_exe.perl to avoid splitting and a post-rule in tagger_exe.perl.

The rules could be:
 
if "correos" is found and was not tagged as noun, then we split in: _corred_ VERB / _os_ PROUN

if "desse" is found and was not tagged as a verb, then we split in: _de_ PRP / _esse_ DET or PROUN??? (maybe is not the best solution)


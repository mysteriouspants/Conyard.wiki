Previously I have used absolutely evil C Preprocessor macros to generate code; this is a new experiment in using Ruby to generate such code. The idea is that this project can generate mostly-filled out code for you to use, but providing more customisability than something the preprocessor dragged in.

Additionally, I plan on investigating this concept for the purposes of generating repetitive code, such as Cocoa serialisations and copying.

Conyard is now a Ruby Gem. You can install it using normal Gem commands:

    [sudo] gem install conyard

From there, Conyard functions like a normal Gem. If I wanted a fast vector of `CGPoint`s, I'd use the following:

    conyard-vector generate pointvec CGPoint pointvec nil nil

... Which is the code equivalent of "Siri, make a fast C vector of type name `pointvec` that contains `CGPoint` data in the files `pointvec.gen.h` and `pointvec.gen.c`" only Siri won't write code for you. I, on the other hand, will.
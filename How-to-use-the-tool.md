Once the MFE is installed in your favorite platform, it is time to start using it with a very simple example. As it has been pointed out in the installation section, although all the tools come with the MFE, you only need to worry about those you are interested in. In this section we illustrate the use of the CRC and MTT tools. The CRC is completely implemented in Maude, and therefore can be executed on its official distribution. However, the MTT requires the version of Maude extended with hooks and appropriate back-end tool for the termination proofs. Please, follow the instruction in the installation section. You can still try the example below, appropriate messages will be provided when the termination proofs are attempted.

We assume that `MFE.zip` file was unzipped in your home directory. If you have done it somewhere else, please, change the paths below.

Let us use the following command to execute Maude and load the MFE:

    $ maude ~/MFE/src/mfe.maude
        \||||||||||||||||||/
      --- Welcome to Maude ---
        /||||||||||||||||||\
    Maude-mfe-hooks 2.7.1 built: Aug 31 2016 12:24:20
      With termination checker extension
     Copyright 1997-2016 SRI International
      Mon Sep 26 12:00:14 2016

     Full Maude 2.7e September 22th 2016

    The Maude Formal Environment 1.0b
       Inductive Theorem Prover - July 20th 2010
       Sufficient Completeness Checker 2a - August 2010
       Church-Rosser Checker 3p - August 30th 2016
       Coherence Checker 3p - August 30th 2016
       Maude Termination Tool 1.5j - August 11th 2014
        
If the Maude banner and the info of every tool has been shown, Maude has been correctly started.

The first thing you need to keep in mind is that the MFE is built on Full Maude, and that all commands entered to the MFE must go between parentheses. Modules may be entered either with or without them, but you must be familiar with the way to do it. If you are not familiar with the use of Full Maude, perhaps you should give a quick read to Sections [5.1](http://maude.lcc.uma.es/manual271/maude-manualch15.html#x80-23800015.1) and [5.2](http://maude.lcc.uma.es/manual271/maude-manualch15.html#x80-23900015.2) of the Maude manual to have a basic idea of how using Maude modules into Full Maude, or what happens if you enter a command without parentheses to Full Maude. If you don't want to read it yet, don't worry, just make sure that all modules and commands you enter go between parentheses.

Any of the tools in the environment can be used on any module loaded either in Maude or in Full Maude. To simplify things, and following our own advice, we will use parentheses everywhere.

Let us consider the following specification of the natural numbers with constructors `0` and `s` and commutative operations `_+_` and `_*_`.

Note that both Maude and Full Maude automatically include in every module the predefined `BOOL` module. Since built-ins cannot be handled by the CRC and most of the other tools in the MFE, we use the `set include BOOL off` command before entering the module. If you need the booleans, the usual things to do is including `TRUTH-VALUE`, where the sort `Bool` and constants `true` and `false` are defined, but avoiding built-in operations such as `_==_` and `_=/=_`.

To simplify the interaction with the different tools, we select the tool we are interested in and enter commands for it. If we want to deal with pending proof obligations in other tools we just need to select it. We can move from one tool to another, and MFE will keep the state of the interaction with each of the tools for us. Check the commands on the [Reference](List-of-commands) section for getting the current state of the tools or asking for a list of available commands.

## MTT set up

We will complete a proof of the Church-Rosser property of the above specification. To get it, we will use the CRC tool for checking local confluence and sort-decreasingness, and the MTT for the termination proof. Since tools can submit proof obligations to corresponding tools in the environment, we can carry on our proof in the CRC. However, since the MTT will be internally used, we need to set it up, and specifically, indicate which is the external tool to be used (the name given in the `mfe.config` file).

We can do this just by selecting the MTT tool and the external tool for it.

    Maude> (select tool MTT .)
    The MTT has been set as current tool.

    Maude> (select external tool aprove .)
    aprove is now the current external tool.
  
## Check of the Church-Rosser property

To select the CRC we type the following command.

    Maude> (select tool CRC .)
    The CRC has been set as current tool.
        
To run the Church-Rosser check on the above module `MYNAT`, we may enter the following command.

    Maude> (ccr MYNAT .)

    Church-Rosser check for MYNAT
    The following critical pairs must be proved joinable:
      cp MYNAT4
        s(N:MyNat +(#2:MyNat +(N:MyNat * #2:MyNat)))
        = s(#2:MyNat +(N:MyNat +(N:MyNat * #2:MyNat))).
           The module is sort-decreasing.
       
First, note that most commands are available in an abbreviated form. In this case we could have used either `ccr` or `check Church-Rosser`. Check the help of the tool for a list of available commands and their short versions.

The tool gives as result the critical pairs that could not join, if any, and the a set of membership obligations for sort-decreasingness. In this case, one critical pair is given, and since no memberships are given the tool says the module is sort-decreasing. For a detailed description of the use of the CRC tool and guidelines on how to interpret the proof obligations returned, we recommend to the interested reader to take a look to at the JLAMP paper by Durán and Meseguer.

In this case we can see that the second equation for the multiplication is too general, and if we change it for the test succeeds. Note that the critical pair might also be due to `_+_` not being associative. We could try to modify the specification and see what happens. Notice that the specification may be ground Church-Rosser already, and that it does not require any modification.

    Maude> (fmod MYNAT is
              sort MyNat .
              op 0 : -> MyNat [ctor] .
              op s : MyNat -> MyNat [ctor] .

              op _+_ : MyNat MyNat -> MyNat [comm assoc] .
              op _*_ : MyNat MyNat -> MyNat [comm] .

              vars N M : MyNat .
              eq 0 + N = N .
              eq s(N) + M = s(N + M) .

              eq 0 * N = 0 .
              eq s(N) * M = M + (N * M) .
            endfm)
    Advisory: Module MYNAT redefined.
    Introduced module MYNAT

We can now request a new check.

    Maude> (check Church-Rosser .)
    The CRC for MYNAT has been reset.
    Church-Rosser check for MYNAT
      All critical pairs have been joined.
      The specification is locally-confluent.
      The module is sort-decreasing.

Since there are no unjoinable critical pairs, the tool can conclude that the specification is locally confluent. We can now attempt completing the proof by submitting the pending proof obligation. By using the submit command, the CRC will request the termination proof to the MTT.

    Maude> (submit .)
    The termination goal for the functional part of MYNAT has been submitted to MTT.
    Success: The functional part of module MYNAT is terminating.
    The functional part of module MYNAT has been checked terminating.
    Success: The module is therefore Church-Rosser.
    Success: The module MYNAT is Church-Rosser.

Since the MTT was able to check the termination of the `MNAT` module, the proof of the confluence, and therefore the of Church-Rosser property, is completed.
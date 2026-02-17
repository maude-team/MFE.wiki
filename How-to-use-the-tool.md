Once the MFE is [installed](https://github.com/maude-team/MFE/wiki/How-to-install-the-tool) in your favourite platform, it is time to start using it with a very simple example. 
In this section we illustrate the use of the CRC and SCC tools. 

We assume that `MFE.zip` file was unzipped in your home directory. 
If you have done it somewhere else, please, change the paths below.

Let us use the following command to execute Maude and load the MFE:

    $ maude ~/MFE/src/mfe.maude
		     \||||||||||||||||||/
		   --- Welcome to Maude ---
		     /||||||||||||||||||\
	   Maude++ 3.5.1 built: Nov 10 2025 17:11:31
	     Copyright 1997-2025 SRI International
		   Tue Feb 17 13:45:06 2026

    Full Maude 3.5.1a Nov 12 2025

    The Maude Formal Environment 3.0
      Church-Rosser Checker 3t - Feb 14 2026
      Coherence Checker 3t - Feb 14 2026
      Sufficient Completeness Checker 2b - Feb 14 2026

    MFE> 
        
If the Maude banner and the info of every tool has been shown, Maude has been correctly started.

The first thing you need to keep in mind is that the MFE is built on Full Maude, so the tracing and parsing facilities are substantially limited. 
To minimize these inconveniences, modules to check may be entered on Maude's start up, like in

    $ ~/Maude/maude++-3.5.1/maude ~/MFE/examples/mynat.maude ~/MFE/src/mfe.maude

By loading any ```.maude``` files before ```mfe.maude``` you get all of them loaded while MFE gets executed. 
As we will see below, we can still enter any modules into the MFE environment. 

Any of the tools in the environment can be used on any module loaded either in Maude or in MFE (check the prompt to see which one is active). 

Let us consider the following specification of the natural numbers with constructors `0` and `s` and commutative operations `_+_` and `_*_`, which is available in [`examples/mynat.maude`](https://github.com/maude-team/MFE/blob/master/examples/mynat.maude).

    set include BOOL off .
    
    fmod MYNAT1 is
      sort MyNat .
      op 0 : -> MyNat [ctor] .
      op s : MyNat -> MyNat [ctor] .
    
      op _+_ : MyNat MyNat -> MyNat [comm] .
      op _*_ : MyNat MyNat -> MyNat [comm] .
    
      vars N M : MyNat .
      eq 0 + N = N .
      eq s(N) + M = s(N + M) .
    
      eq 0 * N = 0 .
      eq s(N) * M = M + (N * M) .
    endfm

Note that both Maude and Full Maude automatically include in every module the predefined `BOOL` module. 
Since built-ins cannot be handled by the tools, we use the `set include BOOL off` command before entering the module. 
If you need the booleans, the usual things to do is including `TRUTH-VALUE`, where the sort `Bool` and constants `true` and `false` are defined, but avoiding built-in operations such as `_==_` and `_=/=_`.

First, let us start the tool with the file loaded.

    $ ~/Maude/maude++-3.5.1/maude ~/MFE/examples/mynat.maude ~/MFE/src/mfe.maude

		     \||||||||||||||||||/
		   --- Welcome to Maude ---
		     /||||||||||||||||||\
	   Maude++ 3.5.1 built: Nov 10 2025 17:11:31
	     Copyright 1997-2025 SRI International
		   Tue Feb 17 14:59:40 2026

    Full Maude 3.5.1a Nov 12 2025

    The Maude Formal Environment 3.0
      Church-Rosser Checker 3t - Feb 14 2026
      Coherence Checker 3t - Feb 14 2026
      Sufficient Completeness Checker 2b - Feb 14 2026

We can use Maude commands like `show module .` or `select <module-name> .`.

    MFE> select MYNAT1 .
    The MYNAT1 has been set as current module.
    MFE> show module .
    fmod MYNAT1 is
      sorts MyNat .
      op 0 : -> MyNat
        [ctor ] .
      op _*_ : MyNat MyNat -> MyNat
        [comm ] .
      op _+_ : MyNat MyNat -> MyNat
        [comm ] .
      op s : MyNat -> MyNat
        [ctor ] .
      eq 0 * N:MyNat
        = 0 .
      eq M:MyNat * s (N:MyNat )
        = M:MyNat + (N:MyNat * M:MyNat ) .
      eq 0 + N:MyNat
        = N:MyNat .
      eq M:MyNat + s (N:MyNat )
        = s (N:MyNat + M:MyNat ) .
    endfm

To simplify the interaction with the different tools, we select the tool we are interested in and enter commands for it. 
Check the commands on the [Reference](List-of-commands) section for getting the current state of the tools or asking for a list of available commands.

    MFE> select tool CRC .
    The CRC has been set as current tool.

    MFE> ccr MYNAT1 .
    Church-Rosser check for MYNAT1
    The following critical pairs must be proved joinable:
      cp MYNAT14
        s (N:MyNat + (#2:MyNat + (N:MyNat * #2:MyNat )))
        = s (#2:MyNat + (N:MyNat + (N:MyNat * #2:MyNat ))).
    The module is sort-decreasing.

First, note that most commands are available in an abbreviated form. 
In this case we could have used either `ccr` or `check Church-Rosser`. 
Check the help of the tool (with the `<tool-name> help` command) for a list of available commands and their short versions.

The tool gives as result the critical pairs that could not join, if any, and the a set of membership obligations for sort-decreasingness. 
In this case, one critical pair is given, and since no memberships are given the tool says the module is sort-decreasing. 
For a detailed description of the use of the CRC tool and guidelines on how to interpret the proof obligations returned, we recommend to the interested reader to take a look to at the JLAMP paper by Durán and Meseguer.
Following the procedure described there, one can prove that the specification is indeed ground confluent.

Notice that the specification may be ground Church-Rosser already, and that it does not require any modification.
Nevertheless, in this case we can see that the second equation for the multiplication is too general, and if we change it for the test succeeds. 
Note that the critical pair might also be due to `_+_` not being associative. 
We could try to modify the specification and see what happens. 

Let us enter a new module, in this case directly on th etool while in operation. 

    MFE> set include BOOL off .
    set include BOOL off
    MFE> fmod MYNAT2 is
    >   sort MyNat .
    >   op 0 : -> MyNat [ctor] .
    >   op s : MyNat -> MyNat [ctor] .
    > 
    >   op _+_ : MyNat MyNat -> MyNat [comm assoc] .
    >   op _*_ : MyNat MyNat -> MyNat [comm] .
    > 
    >   vars N M : MyNat .
    >   eq 0 + N = N .
    >   eq s(N) + M = s(N + M) .
    > 
    >   eq 0 * N = 0 .
    >   eq s(N) * M = M + (N * M) .
    > endfm
    Introduced module MYNAT2

We can now request a new check.

    MFE> ccr MYNAT2 .
    Church-Rosser check for MYNAT2
    All critical pairs have been joined.
    The specification is locally-confluent.
    The module is sort-decreasing.

Since there are no unjoinable critical pairs, the tool can conclude that the specification is locally confluent. 
A proof of termination is still required. 

The SCC tool works similarly. 
After selecting the tool, we can request the check of any available module. 

    MFE> select tool SCC .
    The SCC has been set as current tool.
    MFE> scc MYNAT2 .
    Sufficient completeness check for MYNAT2
    Completeness counter-examples: none were found
    Freeness counter-examples: none were found
    Analysis: it is complete and it is sound
    Ground weak termination: not proved
    Ground sort-decreasingness: not proved

Let us "forget" an equation to see how the tool responds. 

    MFE> fmod MYNAT2 is
      sort MyNat .
      op 0 : -> MyNat [ctor] .
      op s : MyNat -> MyNat [ctor] .
    
      op _+_ : MyNat MyNat -> MyNat [comm assoc] .
      op _*_ : MyNat MyNat -> MyNat [comm] .
    
      vars N M : MyNat .
      eq 0 + N = N .
      eq s(N) + M = s(N + M) .
    
      eq 0 * N = 0 .
    endfm

The answer now show a counterexample, pointing to the case not covered by the equations. 

    MFE> scc MYNAT2 .
    Sufficient completeness check for MYNAT2
    Completeness counter-examples: s (0 )* s (0 )with sort MyNat
    Freeness counter-examples: none were found
    Analysis: it is complete and it is sound
    Ground weak termination: not proved
    Ground sort-decreasingness: not proved

What the tool says is that s(0) * s(0) is a simplified term which has operators not declared as constructors. 
We could make `_*_` a constructor, of course, but the usual situation implies that the specification is missing equations defining operators. 
In this case, the `_*_` is not well defined, and the removed equation is indeed necessary to cover that case. 

<!---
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
       
We can now attempt completing the proof by submitting the pending proof obligation. By using the submit command, the CRC will request the termination proof to the MTT.

    Maude> (submit .)
    The termination goal for the functional part of MYNAT has been submitted to MTT.
    Success: The functional part of module MYNAT is terminating.
    The functional part of module MYNAT has been checked terminating.
    Success: The module is therefore Church-Rosser.
    Success: The module MYNAT is Church-Rosser.

Since the MTT was able to check the termination of the `MNAT` module, the proof of the confluence, and therefore the of Church-Rosser property, is completed.

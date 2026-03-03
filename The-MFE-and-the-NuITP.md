In previous versions of the MFE several other tools were available, including the [ITP](http://maude.sip.ucm.es/~clavel/pubs/my-itp-prole05.pdf), the [MTT](https://maude.lcc.uma.es/MTT/), and others. 
However, the MFE is going trough a major refactoring, and currently only the CRC, ChC and SCC tools are available inside the environment. 

There might be cases in which one may want to interact with other tools. 
E.g., one may want to use the [NuITP](https://nuitp.webs.upv.es/) to check a specification terminating given an RPO or to check some proof obligation. 
Even though one may always move from one tool to the other, interactions with the MFE and the NuITP may happen without leaving Maude. 

For instance, one may initiate Maude with the desired modules (or load them afterwards) and then directly load the tool of choice with the user modules available. 
E.g., completing the file names with the corresponding paths if somewhere else,

```
% maude my-module.maude
   \||||||||||||||||||/
 --- Welcome to Maude ---
   /||||||||||||||||||\
   Maude git-eafdb6 built: Feb 19 2026 20:00:00
   Copyright 1997-2025 SRI International
 Tue Mar  3 00:00:46 2026

   Full Maude 3.5.1a Nov 12 2025

Maude> load mfe.maude
   The Maude Formal Environment 3.0
     Church-Rosser Checker 3t - Feb 14 2026
     Coherence Checker 3t - Feb 14 2026
     Sufficient Completeness Checker 2b - Feb 14 2026

MFE> select tool CRC .
The CRC has been set as current tool.
MFE> ccr MY-MODULE .
Church-Rosser check for MY-MODULE
The following critical pairs must be proved joinable:
 ...
The module is sort-decreasing.
```
When you have finished with the MFE, you can leave it with a `q`(quit) command, giving control to Maude.

```
MFE> q
result Configuration: (none).Configuration
Maude> 
```
Then, you can run the NuITP by loading its specification
```
Maude> load ~/git/nuitp/codigo/NuITP.maude  

   ===================================
                  NuITP
         Inductive Theorem Prover
      for Maude Equational Theories
      (alpha 36 built Feb 16th 2026)
   ===================================
           Copyright 2021-2026
   Universitat Politècnica de València
   ===================================


NuITP> 
```
And go on interacting with the tool, having your modules still in Maude. 
```
NuITP> set module MY-MODULE .

 Module MY-MODULE is now active.

NuITP> check rpo .

 RPO order defined in module MY-MODULE appears to be consistent with the equations.

NuITP>
```
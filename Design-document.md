Here we document the initial design requirements.  The goal is to get a minimal functional product using good design principles, whose function can be elaborated later in a process driven by issues that get resolved by commits.  With this process everybody sees what the goal is and how things progress.

Rayon's inputs are:
1. A knowledge multigraph (output by MetagraphML) structured as a tabular file of nodes and edges. The working example contains 57K nodes consisting of graphs of (in order of decreasing frequency), 31K MetapathML terms, 28K GO terms, 20K proteins, 16K InterPro terms, 2.2K Reactome terms, and 335 KEGG pathways.  Some 6.3M edges connect those nodes.
2. Metadata for the knowledge multigraph.
3. Metadata for a condition of interest.
4. A list of proteins positively associated with a condition of interest.
5. A list of proteins negatively associated with a condition of interest.

Rayon's output will be:
1. A tabular file containing a knowledge multigraph that is specific for the condition of interest.  This multigraph is the result of a winnowing process currently implemented in MetapathML which initially used by importation.  It is anticipated this algorithm may change and perhaps be implemented inside rayon.
2. A file of statistics derived from the inputs and the winnowing process, in JSON format suitable for inclusion into a web page.
3. A log file of the rayon run.

Rayon will be implemented in python as an app inside a python package for python 3.8 and above.  It is important that this package be installable and runnable under linux and MacOS with little external configuration.  

Rayon shall be developed using good software development practices that can serve as a model for others.
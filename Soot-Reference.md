* Scene:
    * application classes (to be analyzed)
    * the main class (entry point)
    * points-to info
    * call-graphs
* Points-to analysis: SPARK, Paddle, VTA, CHA
     * It seems like VTA has more information than SPARK, but some of them might be wrong
* A Unit is a statement
    * Get values used in it: getUseBoxes
    * Get valued defined in it: getDefBoxes
    * Get units jumping to it: getBoxesPointingToThis
    * Get units it is jumping to: getUnitBoxes
* Boxes is a reference
    * UnitBoxes: code, branching
    * ValueBoxes
* Four IR are parallel, having different characteristics:
    * Baf: bytecode similar
    * Jimple: 3-address, semi-like Java, applicable to most analysis
    * Shimple: SSA form, simplifies analysis
    * Grimp: more human-readable than Jimple
* Inter-procedural analysis: “-w” whole-program analysis switch
    * `cg` phase
    * `wjtp` phase: whole jimple transformation pack
    * `wjap`
    * “-W” switch will further add whole-program optimizations:
        * `wjop`
    * What is wjpp? Pre-processing pack
* List help for a pack: `java soot.Main -ph PACK`
* -include-all All classes referred to by any argument classes will be treated as application classes.
* `-f J` to produce a Jimple file
* The data-flow framework
    * Backwards or forwards flow analysis?
    * Branching or not?
    * May or must analysis?
    * Soot data-flow framework is designed to handle any form of cfg implementing the interface soot.toolkits.graph.DirectedGraph
* Soot provides four implementations of flow sets: ArraySparseSet, ArrayPacked-Set, ToppedSet and DataFlowSet. We will describe only the first three.
    * ArraySparseSet is an unbounded flow set. The set is represented as an array of references
    * ArrayPackedSet is a bounded flow set. Requires that the programmer provides a FlowUniverse object
    * ToppedSet wraps another flow set (bounded or not) adding information regarding whether it is the top set (⊤) of the lattice.
* CFG
    * BriefUnitGraph is very simple in the sense that it doesn’t have edges representing control flow due to exceptions being thrown.
    * ExceptionalUnitGraph includes edges from throw clauses to their handler (catch block, referred to in Soot as Trap), that is if the trap is local to the method body.
    * TrapUnitGraph like ExceptionalUnitGraph, takes into account exceptions that might be thrown.
* 

* CHA: Class Hierarchy Analysis - it assumes that all reference variables can point to any object of the correct type
* 
* The call graph has methods to query for the edges coming into a method, edges coming out of method and edges coming from a particular statement (edgesInto(method), edgesOutOf(method) and edgesOutOf(statement), respectively
* IR for Abstracting CFG: https://github.com/domainexpert/sootexamples/tree/master/intermediate_representation/src/dk/brics/soot/intermediate
* Implement the analysis interface: https://github.com/Sable/soot/wiki/Implementing-an-intra-procedural-data-flow-analysis-in-Soot#3-implementing-the-analysis-interface
* 


```
    IMPLICIT_DATAFLOW_ALL   = False
    ONE_COMPONENT_AT_A_TIME = False
    NO_EXCEPTIONAL          = True
    NO_CALLBACKS            = False

    feature_opts = []

    if IMPLICIT_DATAFLOW_ALL:
        feature_opts.extend(["-i", "ALL"])
    if ONE_COMPONENT_AT_A_TIME:
        feature_opts.append("-ot")
    if NO_EXCEPTIONAL:
        feature_opts.append("-ne")
    if NO_CALLBACKS:
        feature_opts.append("-nc")
```


- [droidsafe-src/SootUtils.java at master · MIT-PAC/droidsafe-src](https://github.com/MIT-PAC/droidsafe-src/blob/master/src/main/java/droidsafe/utils/SootUtils.java)



- [Implementing an intra procedural data flow analysis in Soot · Sable/soot Wiki](https://github.com/Sable/soot/wiki/Implementing-an-intra-procedural-data-flow-analysis-in-Soot)
- [java - Is it Possible to Use the Soot Analyses Without Calling soot.Main.main(...)? - Stack Overflow](https://stackoverflow.com/questions/12703500/is-it-possible-to-use-the-soot-analyses-without-calling-soot-main-main)
- [LNCS 8174 - Instrumenting Android and Java Applications as Easy as abc - RV2013-AndroidTutorial.pdf](https://www.rasthofer.info/publications/paper/RV2013-AndroidTutorial.pdf)


How to create dummyMain (from FlowDroid):

```
//        parseAppResources(apkPath);
//        entryPointCreator = createEntryPointCreator(null);
//        SootMethod dummyMainMethod = entryPointCreator.createDummyMain();
//        // Zhen: looks like for every intent receiver, a null intent is passed in
//        Scene.v().setEntryPoints(Collections.singletonList(dummyMainMethod));
//        if (!dummyMainMethod.getDeclaringClass().isInScene())
//            Scene.v().addClass(dummyMainMethod.getDeclaringClass());
//
//        // addClass() declares the given class as a library class. We need to
//        // fix this.
//        dummyMainMethod.getDeclaringClass().setApplicationClass();
```
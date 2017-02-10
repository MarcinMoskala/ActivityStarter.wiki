Lot's of code generation examples are contained [here](/MarcinMoskala/ActivityStarter/tree/master/generationExamples), where they serve as a test cases (first code class and under that what is expected result from processor). 

Basically, processor is generations Starter class for each annotated Activity, Secvice etc. (or one with at least one annotated field). This Starter contains all methods, we use to start or get Intent for this class. It also always create fill method. This fill method is fund by ActivityStarter and it is started when we use ActivityStarter.fill(this). 

Here are few examples of code and what is generated from it:

```java

```
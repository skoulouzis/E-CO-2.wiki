# Compile
To compile run in E-COCO folder:

`mvn install`

To compile the train module go to the Traning folder and run: 

`mvn clean compile assembly:single`

The generated jar file should be in E-COCO/Traning/target/Traning-1.0-SNAPSHOT-jar-with-dependencies.jar


# Term Extraction 
To extract terms from a simple text file the command is:

`java -jar E-COCO/Traning/target/Traning-1.0-SNAPSHOT-jar-with-dependencies.jar -op x -i <input.txt> -o <terms.csv>`

The input.txt is a simple text file that should contain keywords relevant to a subject. In practice it should contain sentences and keyword that represent a subject. The quality of the classification depends on this step. Therefore the text has to be **concrete and representative** and contain specific nouns. For example expressions like "analyze large data sets and investigate possible solutions" are **not concrete**.

The terms.csv is the output file that contains the extracted terms. The terms are not necessary all valid terms. The word sense disambiguation will resolve the valid terms.  

# Word Sense Disambiguation 

To generate the .avro file from the extracted terms the command is:

`java -jar E-COCO/Traning/target/Traning-1.0-SNAPSHOT-jar-with-dependencies.jar -op w -i <terms.csv> -o  <terms.avro>`

To set the number of terms to disambiguate and the line to start from run:

`java -Dnum.of.terms=2 -Doffset.terms=10 -jar E-COCO/Traning/target/Traning-1.0-SNAPSHOT-jar-with-dependencies.jar -op w -i <terms.csv> -o  <terms.avro>` 

The terms.csv is the extracted terms from the term extraction step described above. 
The terms.avro contains the terms with their definitions (glosses). 

For more options look at the E-COCO/etc/configure.properties file 

# Trouble shooting
## Compile errors 
Command: 

`mvn install`

Error: 

`java.io.IOException: Function not implemented 	at sun.nio.ch.FileDispatcherImpl.lock0(Native Method) 	at sun.nio.ch.FileDispatcherImpl.lock(FileDispatcherImpl.java:90) 	at sun.nio.ch.FileChannelImpl.lock(FileChannelImpl.java:1073) 	at org.eclipse.aether.internal.impl.TrackingFileManager.lock(TrackingFileManager.java:203)`

Cause: The .m2/repository folder is on a Lustre file system so Java doesn't support locks

Solution: Change the local repository in the file apache-maven-${version}/conf/settings.xml e.g. /tmp/.m2/repository

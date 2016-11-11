# Compile
To compile run in E-CO-2 folder:

`mvn install`

To compile the train module go to the training folder and run: 

`mvn clean compile assembly:single`

The generated jar file should be in E-COCO/target/training-1.0-SNAPSHOT-jar-with-dependencies.jar


To compile the classification module go to the classification folder and run: 

` mvn clean compile assembly:single`

The generated jar file should be in E-CO-2/classification/target/classification-1.0-SNAPSHOT-jar-with-dependencies.jar

# Term Extraction 
To extract terms from a simple text file using a hadoop cluster:

`hadoop jar E-CO-2/training/target/training-1.0-SNAPSHOT-jar-with-dependencies.jar -op x -i <input_folder> -o <output_file.csv> -p E-CO-2/etc/configure.properties`


The input_folder should contain text files relevant to the category we want to train for. Files can be expert definitions etc. such as wikipedia articles. The quality of the classification depends on this step. Therefore the text has to be **concrete and representative** and contain specific nouns. For example expressions like "analyze large data sets and investigate possible solutions" are **not concrete**.

The output_file.csv is the output file that contains the extracted terms.

For example, in order to create the category vector for the competence DSDA01 you can run: 
 
`hadoop jar E-CO-2/training/target/training-1.0-SNAPSHOT-jar-with-dependencies.jar -op x -i E-CO-2/Competences/data_analytics/data_analytics-DSDA01_predictive_analytics/ -o DSDA01.csv -p E-CO-2/etc/configure.properties` 

For more options look at the E-COCO/etc/configure.properties file 


# Classification
Assuming we have defined as many categories as we need we can now classify a text document based on these categories. To classify simple text files using a hadoop cluster execute:

`hadoop jar E-CO-2/classification/target/classification-1.0-SNAPSHOT-jar-with-dependencies.jar -op c -i <textdocs_folder> -o <output_folder> -c <categories_folder> -p E-CO-2/etc/classification.properties `


The textdocs_folder is a folder that should contain text files that we want to classify. The output_folder is the folder to save the results and should exists. The categories_folder is the folder that contains the csv files generated form the training step. Each csv file should be contained on it's own separate folder.  

For example: 

`hadoop jar E-CO-2/classification/target/classification-1.0-SNAPSHOT-jar-with-dependencies.jar -op c -i textdocs -o output -c E-CO-2/Competences/ -p E-CO-2/etc/classification.properties`



# Trouble shooting
## Compile errors 
Command: 

`mvn install`

Error: 

`java.io.IOException: Function not implemented 	at sun.nio.ch.FileDispatcherImpl.lock0(Native Method) 	at sun.nio.ch.FileDispatcherImpl.lock(FileDispatcherImpl.java:90) 	at sun.nio.ch.FileChannelImpl.lock(FileChannelImpl.java:1073) 	at org.eclipse.aether.internal.impl.TrackingFileManager.lock(TrackingFileManager.java:203)`

Cause: The .m2/repository folder is on a Lustre file system so Java doesn't support locks

Solution: Change the local repository in the file apache-maven-${version}/conf/settings.xml e.g. /tmp/.m2/repository

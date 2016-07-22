# Term Extraction 
To extract terms from a simple text file the command is:

`-op x -i <input.txt> -o <terms.csv>`

The input.txt is a simple text file that should contain keywords relevant to a subject. In practice it should contain sentences and keyword that represent a subject. The quality of the classification depends on this step. Therefore the text has to be **concrete and representative** and contain specific nouns. For example expressions like "analyze large data sets and investigate possible solutions" are **not concrete**.

The terms.csv is the output file that contains the extracted terms. The terms are not necessary all valid terms. The word sense disambiguation will resolve the valid terms.  
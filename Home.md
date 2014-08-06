## Installation of the CanvasDB system
Step 0. Create a directory on your local computer
```
On my computer, I'm using '/Volumes/Data/canvasDB/'

```

Step 1. Download code from github
```
Go to the directory you have created in step 0 
$ cd /Volumes/Data/canvasDB/
and do 
[TODO: Write github command here]
or
$ curl -O [Write github path here]/master.zip 
$ unzip master.zip

```

Step 2. Set the current path to 'rootDir' in canvasDB.R
```
Use any text editor for this, and change the line 

rootDir <- "/Users/adame789/Desktop/canvasDB/" # Path to this directory, where R code is located 

to

> rootDir <- "/Volumes/Data/canvasDB/" # Path to this directory, where R code is located  

```

Step 3. Set paths to local ANNOVAR installation
```
On my computer, ANNOVAR is installed under /Volumes/Data/tools/annovar/

Open the canvasDB_config.R file in an editor and set the 
full paths to ANNOVAR executables (variable 'ANNOVARpath') 
and ANNNOVAR hg19 database (variable 'ANNOVARpathDB').  

In my case, I'm changing the 
ANNOVARpath <- "/opt/annovar/annotate_variation.pl" 
to 
ANNOVARpath <- "/Volumes/Data/tools/annovar/annotate_variation.pl" 

and
      
ANNOVARpathDB <- "/opt/annovar/humandb/" 
to
ANNOVARpathDB <- "/Volumes/Data/tools/annovar/humandb/" 

```

Step 4. Create the CanvasDB variant database and annotation database
```
This step creates databases called 'canvasdb_test' & 'canvasdb_test_annot_hg19' 
and sets permissions for the user to connect and modify these databases. 
The 'canvasdb_test_annot_hg19' database will contain annotations and can be used 
by multiple databases containing variation data. The user ('user') must have 
administrative privileges (including grant-privileges) for the mysql-server.   

$ mysql -u 'user' -p
mysql> create database canvasdb_test;
mysql> grant all privileges on canvasdb_test.* to 'user'@'localhost' identified by 'passwd';
mysql> create database canvasdb_test_annot_hg19;
mysql> grant all privileges on canvasdb_test_annot_hg19.* to 'user'@'localhost' identified by 'passwd';

Check that the databases are present,
 
mysql> show databases like 'canvas%';

This should produce something like this: 

+--------------------------+
| Database (canvas%)       |
+--------------------------+
| canvasdb_test            |
| canvasdb_test_annot_hg19 |
+--------------------------+
2 rows in set (0,00 sec)

Quit mysql, 

mysql> exit

```
Step 5. Download hg19 annotation file and load into local database
```
[TODO: Command for downloading hg19 annotation file from github here]
$ gunzip canvasdb_annot_hg19.sql.gz
$ mysql -u 'user' -p canvasdb_test_annot_hg19 < canvasdb_annot_hg19.sql
```
Step 6. Configure .my.cnf file
```
Open .my.cnf file in editor and write MySQL user name and password.
```

Step 7. Create empty CanvasDB database from within R
```
$ R
> source("canvasDB.R")
> initDB()
```

## Populate database with new variant data

Step 1. Download test dataset from github 
```
This step downloads SNP and indel data for chr21 from 1092 individuals from the 1000 Genomes Project, formatted in a way the can be imported into CanvasDB.  
```
```
$ cd /Volumes/Data/canvasDB/
[TODO: Write github command here]
or
$ curl -O [Write github path here]/master.zip 
$ unzip master.zip

```

Step 2. Download meta data file for test samples
```
This step downloads the annotation file '1000g_samples_chr21.txt' which contains meta information about the 1000 genomes test data and paths to variant data files. 
in a way the can be imported into CanvasDB.  
```
```
$ cd /Volumes/Data/canvasDB/
[TODO: Write github command here]
or
$ curl -O [Write github path here]/master.zip 
$ unzip master.zip

```

Step 3. Populate database using batchImport() function
```
This step loads all the test data into the new installation of CanvasDB.  
```
```
$ R
> source("canvasDB.R")
> batchImport("1000g_samples_chr21.txt")
```

## Filter candidate SNPs and indels
Bla, bla... Assuming that files were canvasIds 1,2,3. Try this:
```
> filterSNPs(c("sample1")) - Finds SNPs only present in sample1 (but not in 2 or 3)
> filterSNPs(c("sample1","sample2")) - Finds SNPs present in sample1 and sample2 (but not in 3)
> filterIndels(c("sample1")) - Finds indels only present in sample1 (but not in 2 or 3)
> filterIndels(c("sample1","sample2")) - Finds indels present in sample1 and sample2 (but not in 3)                                      
> filterRecessive()
> filterDominant()
etc...

```


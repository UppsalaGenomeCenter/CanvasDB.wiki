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
The annotation database ('canvasdb_test_annot_hg19') will contain general annotations 
and can be used by multiple databases containing variation data. 

The user ('user') must have administrative privileges for the mysql-server.   

$ mysql -u 'user' -p
mysql> create database canvasdb_test;
mysql> create database canvasdb_test_annot_hg19;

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

Note that this is a substantial amount of data, and the import times may require around 1h.

You can then check the imported data: 

$ mysql -u 'user' -p
mysql> USE DATABASE canvasdb_test_annot_hg19;
mysql> SHOW TABLES;
+------------------------------------+
| Tables_in_canvasdb_test_annot_hg19 |
+------------------------------------+
| annot_score                        |
| annot_snp137_indels                |
| annot_snp137_indels_common         |
| annot_snp137_single                |
| annot_snp137_single_common         |
+------------------------------------+
5 rows in set (0,00 sec)

mysql> SELECT * FROM `annot_score` LIMIT 0,5;
+----------------+------+----------+--------+------+------------+-------+
| SNP_id         | sift | polyphen | phylop | lrt  | mut_taster | gerp  |
+----------------+------+----------+--------+------+------------+-------+
| chr1|69091|A|C | 0.06 |     0.82 |   0.01 | 0.29 |       0.98 | -4.04 |
| chr1|69091|A|G | 0.06 |     0.00 |   0.00 | 0.29 |       0.98 | -4.04 |
| chr1|69091|A|T | 0.06 |     0.82 |   0.01 | 0.29 |       0.98 | -4.04 |
| chr1|69092|T|A | 0.24 |     1.00 |   0.53 | 0.29 |       0.99 |  0.79 |
| chr1|69092|T|C | 0.24 |     1.00 |   0.15 | 0.29 |       0.98 |  0.79 |
+----------------+------+----------+--------+------+------------+-------+
5 rows in set (0,04 sec)

mysql> quit


```
Step 6. Configure .my.cnf file and test RMySQL-package. 
```
In the directory where you downloaded the canvasDB-files, there should be a file called '.my.cnf'. 
This file is used by the R-scripts to access login-information to the canvas-databases. 

The user/password used in this step need not be the same user as the one that created the databases in Step 4, but will need to have read/write permissions on the mysql-databases created in that step. 

Open .my.cnf file in a text editor and modify the MySQL user name and password.

Start R and make sure that the needed R-packages are installed. Type the following: 

$ R
> require("RMySQL")

If this doesn't produce something like: 

Loading required package: RMySQL
Loading required package: DBI
> 

You need to install RMySQL. Please refer to the R-manual for this, but for me, 

>install.packages("RMySQL") 

usually does the trick. After successful installation, continue with:

> drv <- dbDriver("MySQL") 
> con  <- dbConnect(drv, default.file = "/Volumes/Data/canvasdb/.my.cnf", group = "canvasdb_test")
> dbGetQuery(con,"SHOW DATABASES LIKE 'canvas%';")
        Database (canvas%)
1            canvasdb_test
2 canvasdb_test_annot_hg19
> dbDisconnect(con) 
> q()

```

Step 7. Create empty CanvasDB database from within R
```
$ R
> source("canvasDB.R")
> initDB()
> q()

Using the mysql-client, check so that the 4 expected tables were created:

$ mysql -u 'user' -p
mysql> use canvasdb_test;
mysql> show tables;
+-------------------------+
| Tables_in_canvasdb_test |
+-------------------------+
| indel_summary           |
| runs                    |
| samples                 |
| snp_summary             |
+-------------------------+
4 rows in set (0,00 sec)
mysql> quit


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


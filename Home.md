## Installation of the CanvasDB

Step 1. Download code from github
[TODO: Write github command here]

Step 2. Set full path to 'rootDir' in canvasDB.R

Step 3. Set full paths to local ANNOVAR executables and database in file canvasDB_config.R

Step 4. (Optional) Change names for CanvasDB variant database and annotation database in file canvasDB_config.R

Step 5. Create the CanvasDB variant database and annotation database
```
$ mysql -u 'user' -p
mysql> create database canvasdb_test_hg19;
mysql> grant all privileges on canvasdb_test_hg19.* to 'user'@'localhost' identified by 'passwd';
mysql> create database canvasdb_test_annot_hg19;
mysql> grant all privileges on canvasdb_test_annot_hg19.* to 'user'@'localhost' identified by 'passwd';
```
Step 6. Download the hg19 annotation file from github and load into local database
[ TODO: Command for downloading hg19 annotation file from github here]
```
$ gunzip canvasdb_annot_hg19.sql.gz
$ mysql -u 'user' -p canvasdb_test_annot_hg19 < canvasdb_annot_hg19.sql
```
Step 7. Configure .my.cnf file
[TODO: Add user and database details in .my.cnf template file...]

Step 8. Create empty CanvasDB database from within R
```
$ R
> source("canvasDB.R")
> initDB()
```

## Populate database with new variant data

Step 1. create data folder and subfolders with SNPs and indels. 
[TODO: Add to template file...]

Step 2. populate database using batchImport() function
```
$ R
> source("canvasDB.R")
> batchImport("canvasdb_testdatafile.txt")
```
[ TODO: # check that database tables are created!]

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


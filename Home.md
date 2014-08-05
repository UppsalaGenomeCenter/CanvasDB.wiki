Welcome to the CanvasDB wiki!

************ Installation of the CanvasDB *****************

## Set paths and create database

1. Download code from github
[TODO: Write github command here]

2. Set full path to 'rootDir' in canvasDB.R

3. Set full path to ANNOVAR!! in canvasDB_annotate!? - TODO!! Add this step here!

4. Create the CanvasDB variant database and annotation database
$ mysql -u 'user' -p
mysql> create database canvasdb_test_hg19;
mysql> grant all privileges on canvasdb_test_hg19.* to 'user'@'localhost' identified by 'passwd';
mysql> create database canvasdb_test_annot_hg19;
mysql> grant all privileges on canvasdb_test_annot_hg19.* to 'user'@'localhost' identified by 'passwd';

5. Download the hg19 annotation file from github and load into local database
[ TODO: Command for downloading hg19 annotation file from github here]
$ gunzip canvasdb_annot_hg19.sql.gz
$ mysql -u 'user' -p canvasdb_test_annot_hg19 < canvasdb_annot_hg19.sql
 
6. Configure .my.cnf file
[TODO: Add user and database details in .my.cnf template file...]

7. Create empty CanvasDB database from within R
$ R
> source("canvasDB.R")
> initDB()  [TODO: # check that database tables are created!]



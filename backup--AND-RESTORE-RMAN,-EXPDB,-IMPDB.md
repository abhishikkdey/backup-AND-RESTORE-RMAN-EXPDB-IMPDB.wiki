# BACKUP SPFILE

<img width="1358" height="384" alt="image" src="https://github.com/user-attachments/assets/6e10eea1-3e34-4dd6-9e7d-9e5c99893319" />

BACKUP PIECE IS STORE UNDER '/u01/app/oracle/fast_recovery_area/ORCL/backupset/'

 # BACKUP SPFILE

'backup current controlfile;'

'/u01/app/oracle/fast_recovery_area/ORCL/autobackup/'

<img width="1360" height="376" alt="image" src="https://github.com/user-attachments/assets/4dff5379-9355-4d1f-b470-d038f20cc806" />

# BACKUP OF DATABASE AND ARCHIVE LOG

'backup database plus archivelog;'

# to take backup of particular datafile use datafile id to view this id

'select file_name, file_id, tablespace_name from dba_data_files;'

<img width="829" height="158" alt="image" src="https://github.com/user-attachments/assets/c46f3a59-9d5c-411b-a859-00a08b32cd60" />

backup of datafile

'backup datafile 5;'

<img width="1354" height="334" alt="image" src="https://github.com/user-attachments/assets/6608887c-bf21-49de-ac0e-0fb0a4b8af8e" />

'backup datafile '/u01/app/oracle/oradata/ORCL/users01.dbf';'

<img width="1357" height="334" alt="image" src="https://github.com/user-attachments/assets/53fd46d6-34cd-46c5-a7d5-b771fc852427" />

# to view parameter of rman

'show all;'

<img width="1034" height="361" alt="image" src="https://github.com/user-attachments/assets/22a511c2-93dc-490f-ae55-32add0d2849e" />

# cold backup

'cp *.dbf /u02/cold_backup'
'cp *.log /u02/cold_backup'
'cp control01.ctl /u02/cold_backup'

# restore spfile and pfile
RMAN> startup nomount

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora'

starting Oracle instance without parameter file for retrieval of spfile

'restore spfile from '/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2026_03_29/o1_mf_s_1229200772_nwlj5doo_.bkp';'

<img width="1335" height="212" alt="image" src="https://github.com/user-attachments/assets/8508b5f5-36d4-40b5-a554-02e25626d44f" />

'restore controlfile from '/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2026_03_29/o1_mf_s_1229200772_nwlj5doo_.bkp';'

<img width="1184" height="227" alt="image" src="https://github.com/user-attachments/assets/13acecc1-7889-4f59-ab6d-2f02817f47d5" />

<img width="707" height="97" alt="image" src="https://github.com/user-attachments/assets/335f0a21-77ac-442a-ab42-e389452d1e5e" />

'restore database;'

'recover database;'

'alter database open resetlogs;'

# incremental level 0 backups

'backup incremental level 0 database;'

<img width="811" height="290" alt="image" src="https://github.com/user-attachments/assets/46c4512f-d4df-4acb-9150-5862ea115613" />

'create table emp_copy as select * from emp;'

'insert into emp_copy select * from emp_test;'

# level 1 backup

'backup incremental level 1 database;'

<img width="1352" height="448" alt="image" src="https://github.com/user-attachments/assets/3f629185-d54d-4592-9651-bba40316c83b" />

# cumulative backup always start with level 0

'backup incremental level 1 cumulative database;'

<img width="1360" height="412" alt="image" src="https://github.com/user-attachments/assets/db27900a-6a52-4f21-b0c1-cb4ff79d95dc" />

<img width="658" height="159" alt="image" src="https://github.com/user-attachments/assets/bb267f58-5e7d-4e00-bbc3-8aa9c4d93056" />

# user datafile remove by user then how to restore user datafile from backup

<img width="551" height="169" alt="image" src="https://github.com/user-attachments/assets/45b692c3-3a84-4258-ba6b-8e5b5a4f8632" />

' alter database datafile '/u01/app/oracle/oradata/ORCL/users01.dbf' offline;'

'restore datafile 7;'

'recover datafile 7;'

'alter database datafile 7 online;'

<img width="665" height="395" alt="image" src="https://github.com/user-attachments/assets/654b565f-2ef3-485a-8b62-68f355df46e0" />

# backup database from one serer (vm) and restore from another vm server

## copy and transfer the autoback through scp

'scp o1_mf_s_1229295314_nwodj37l_.bkp oracle@192.168.21.193:/u02/backup'


<img width="1338" height="206" alt="image" src="https://github.com/user-attachments/assets/d1242a3f-c504-4584-b8db-3573f387d845" />

'scp -r 2026_03_30 oracle@192.168.21.193:/u02/backup'

<img width="439" height="121" alt="image" src="https://github.com/user-attachments/assets/f1e0102d-4127-4382-9f31-b2b231f95ac1" />

<img width="899" height="184" alt="image" src="https://github.com/user-attachments/assets/56f6b0bf-65da-410b-8e4a-38c01286dc7d" />

<img width="739" height="176" alt="image" src="https://github.com/user-attachments/assets/9d9e65c8-0083-4bf7-b69e-ecf651f9a36f" />

'cat initorcl'

<img width="1266" height="99" alt="image" src="https://github.com/user-attachments/assets/bdaf3e2c-3fc1-4f75-b3b1-6c622e475a13" />


RMAN> startup nomount

Oracle instance started

Total System Global Area    1509945616 bytes

Fixed Size                     8896784 bytes
Variable Size                939524096 bytes
Database Buffers             553648128 bytes
Redo Buffers                   7876608 bytes

RMAN> 

<img width="773" height="269" alt="image" src="https://github.com/user-attachments/assets/40fd41ae-35a5-4421-ad3f-3af5bae5149c" />

'alter database mount;'

'catalog start with '/u02/backup';'

<img width="868" height="295" alt="image" src="https://github.com/user-attachments/assets/4203149a-17f0-4aa0-b8aa-75909e8829ed" />

'restore database;'

<img width="1083" height="262" alt="image" src="https://github.com/user-attachments/assets/e69696b7-5210-4ca9-bb32-005ec548a2bc" />

'recover database;'

'alter database open resetlogs;'



















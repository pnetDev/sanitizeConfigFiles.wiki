**This collection of scripts will find duplicate configuration files**
The output is a list of files. No files are deleted or moved.

The user needs to supply the path to the config files and a searcable filename string.
EG:
#./sanitizeBackupsSysArgs.py /pnetBackup/tftpboot/Routers/current/ CCR1-


**Script Descriptions:**

listFilesOldestFirst.sh      lists the files based on the user input.
prepareConfigFiles.sh        removes lines from config files which cause false results
sanitizeBackupsSysArgs.py    The main script which is executed.
sanitizeBackupsSysArgsQuiet.py  Only duplicate files are shown.
sanitizeBackupsSysArgsVerbose.py Verbose output each step is logged.

These are test files.
Test10.txt
Test1.txt
Test2.txt
Test3.txt
Test4.txt
Test5.txt
Test6.txt
Test7.txt
Test8.txt
Test9.txt



The user needs to supply the config file string and the path to the config files.
EG:

`#./sanitizeBackupsSysArgs.py /pnetBackup/tftpboot/Routers/current/ CCR1-`

The script will then generate a list of config files which match the string CCR1- using this command in listFilesOldestFirst.sh

`#ls /pnetBackup/tftpboot/Routers/current/ CCR1-*`

This list of files is then read into the Python list named 'fileNameList'
The logic is as follows:

* fileNameList[0] becomes the file comparisons are carried out with.
* fileNameList[0] is compared with fileNameList[1]

If no difference is found:
   fileNameList[1] is added to the list 'flagDelete'

if a difference is found
   fileNameList[0] is added to the list 'flagPreserve'
   fileNameList[1] now becomes the file other files are compared with.

flagDelete is printed, these are files which are duplicates.

Things to consider.
Config file backups contain timestamps and other information which will give false alerts. There are shell scripts which will remove these lines from the config files.

prepareConfigFiles.sh - run this is the directory where the config files are saved. Or manually enter the commands.
The contents of the script is:

`clear
echo "" ; echo ""
echo "CAUTION: you are about to altar config files stored in your PWD. Usually this causes no harm."
echo "Press anykey to continue if you know what you are doing."
read key

#Arris:
find . -name '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/Generated/d' "$0"; touch -d "$t" "$0"' {} \;

#BSR:
find . -name '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/configuration/d' "$0"; touch -d "$t" "$0"' {} \;

#uBR:
find . -name  '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/configuration/d' "$0"; touch -d "$t" "$0"' {} \;
find . -name  '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/NVRAM/d' "$0"; touch -d "$t" "$0"' {} \;
find . -name '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/clock-period/d' "$0"; touch -d "$t" "$0"' {} \;

#CCR1
find . -name '*.cfg' -exec bash -c 't=$(stat -c %y "$0"); sed -i -e '/RouterOS/d' "$0"; touch -d "$t" "$0"' {} \;`

The Python script named sanitizeBackupsSysArgsVerbose.py gives a verbose output and is useful for debugging. It's self explanatory.

**SAMPLE OUTPUT VERBOSE VERSION:**

`# ./sanitizeBackupsSysArgsVerbose.py /pnetBackup/tftpboot/CMTSs/today/  mish2- `

This is the file list to process
--------------------------------

/pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-05-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-11-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-06-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-05-16-10.cfg

listLength:  37

Main file:  /pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg
dir_path:  /pnetBackup/tftpboot/CMTSs/today/

This is Python fileNameList
======================

/pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-05-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-11-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-06-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-05-16-10.cfg


Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-05-03-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-05-03-10.cfg flagged for deletion

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-11-20-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-11-20-10.cfg flagged for deletion

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-06-17-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-06-17-10.cfg flagged for deletion

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-12-16-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-12-16-10.cfg flagged for deletion

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-17-12-17-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-17-12-17-10.cfg flagged for deletion

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg False
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg is different to  /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg will be preserved and has become the new file to compare to for remaining files

Compare result /pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg with /pnetBackup/tftpboot/CMTSs/today/mish2-18-05-16-10.cfg True
        /pnetBackup/tftpboot/CMTSs/today/mish2-18-05-16-10.cfg flagged for deletion

-----------------------------------------------
                 REPORT
-----------------------------------------------


For deletion 6 files
/pnetBackup/tftpboot/CMTSs/today/mish2-15-05-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-11-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-06-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-12-17-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-05-16-10.cfg

For deletion 6 files


For preservation 31 files
/pnetBackup/tftpboot/CMTSs/today/mish2-14-11-15-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-24-14.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-14-12-31-15.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-12.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-01-02-16.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-04-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-06-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-01-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-07-31-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-05-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-14-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-08-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-23-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-09-24-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-15-12-25-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-02-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-03-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-02-09-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-27-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-07-28-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-16-12-22-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-03-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-05-26-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-16-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-17-09-26-11.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-01-21-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-02-07-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-20-10.cfg
/pnetBackup/tftpboot/CMTSs/today/mish2-18-04-22-10.cfg

For preservation        31   files
For deletion            6 files

Total Files Found 37


USAGE:
Some ideas.
You can write a shell script which will call a list of hostnames.
EG: 
`#!/bin/bash
source /root/.bashrc
srcPath=/pnetBackup/tftpboot/CMTSs/today/
sanitize=/opt/findDuplicateConfigs/sanitizeBackupsSysArgsQuiet.py
while read cmtsName
        do
        #echo Processing $cmtsName
        fileName=$(echo $cmtsName)
        $sanitize $srcPath $fileName
done < CMTSName.txt`


You can pipe the output to a txt file.






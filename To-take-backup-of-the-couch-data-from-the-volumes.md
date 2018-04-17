**To Backup**

Step 1: Locate the database files to be backed up.By default, the path will be /var/lib/couchdb directory.To view the contents of the directory change the ownership to other and group by using the command.  

`sudo chmod 777 -R /var/lib/couchdb`

Step 2:Compress and copy the couchdb directory from the path /var/lib/couchdb to the path to backup store.  

**To Restore**  
Step 1: Copy the couchdb directory from backup store to the path /var/lib/couchdb.  
Step 2: Change the file ownership by giving permissions to others and groups using the above command.  
Step 3: Restart the couch service by using the command.  

`sudo service couchdb restart` 

Step 4:Open Futon for recovered databases.

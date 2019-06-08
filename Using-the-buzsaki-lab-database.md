### Add db credentials
Once the Cell Explorer has been added to your Matlab Set Path, you should provide your buzsakilab.com credentials in the file db_credentials. In the Matlab terminal type:

`edit db_credentials`

and replace the two lines below with your credentials in the Matlab file:

`bz_database.rest_api.username = 'user';`

`bz_database.rest_api.password = 'password';`

### Define system paths to data repositories
Paths are generated from the [repository](https://buzsakilab.com/wp/repositories/) definition in the database. For this the root path for the repositories has to be defined in db_credentials. E.g. to use the NYUshare_Datasets (i.e. generate a path to a session from the NYU share), you must define the path to this repository, e.g.:

`bz_database.repositories.NYUshare_Datasets = '/Volumes/buzsakilab/Buzsakilabspace/Datasets';`

Likewise to link to data located in NYUshare_Peter, provide the relative root path:

`bz_database.repositories.NYUshare_Peter = '/Volumes/buzsakilab/peterp03/IntanData';`

This system allows you to define paths that are specific to each system (computer) and separate the system level from the data storage, which could be a local drive hard drive, a centralized network storage, or other storage solutions. 

### Test the db connection in Matlab
Now you can test the connection by typing: 

`sessionName = 'Peter_MS10_170307_154746_concat';`

`sessions = db_load_sessions('session',sessionName);`

`session = sessions{1};`

This will create a matlab structure in your workspace containing all 

There are a couple of database example calls in the Matlab script db_example.m located in the db folder.

To be continued...
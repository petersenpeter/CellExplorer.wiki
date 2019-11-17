## Preparation for using the Buzsaki lab database
To use the [Buzsaki lab database](https://buzsakilab.com/wp/database/) with the Cell Explorer, there are two necessary steps you have to do in Matlab: add your credentials and define the repository paths.

### Add your db credentials
Once the Cell Explorer has been added to your Matlab Set Path, you should provide your buzsakilab.com credentials in the file db_credentials. In the Matlab Command Window type:

`edit db_credentials.m`

In the Matlab file, replace the two lines below with your credentials:

credentials.username = 'user';`

credentials.password = 'password';`

### Define paths to data repositories
Paths are generated from the [repository](https://buzsakilab.com/wp/repositories/) definition in the database. Here you need to define the root path for each repository in db_local_repositories.m. To use the NYUshare_Datasets (load a session located on the NYU share), you must define the path to this repository, e.g.:

`repositories.NYUshare_Datasets = '/Volumes/buzsakilab/Buzsakilabspace/Datasets';`

Likewise to link to data located in NYUshare_Peter, provide the relative root path to this repository:

`repositories.NYUshare_Peter = '/Volumes/buzsakilab/peterp03/IntanData';`

This system allows you to define paths that are specific for each computer-system and separate the access from the data storage, which can be a local drive hard drive, a centralized network storage, or other storage solutions.

### Test db connection
Now you can test the connection by typing:

`sessionName = 'Peter_MS10_170307_154746_concat';`

`sessions = db_load_sessions('sessionName',sessionName);`

`session = sessions{1};`

This will create a Matlab structure in your workspace containing metadata for that session grouped by types. If this works, you are good to go. You can learn more about the data structure and format [here](https://github.com/petersenpeter/Cell-Explorer/wiki/Running-the-cell-metrics-pipeline#data-structure-and-format).

There are a couple of database example calls in the Matlab script [db_example.m](https://github.com/petersenpeter/Cell-Explorer/blob/master/db/db_example.m) located in the db folder.
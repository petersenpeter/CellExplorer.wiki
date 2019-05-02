Once the Cell Explorer has been added to your Matlab Set Path, you should provide your credentials in the file db_credentials. In the Matlab terminal type:

`edit db_credentials`

and replace the two lines below with your credentials in the Matlab file:

`bz_database.rest_api.username = 'user';`

`bz_database.rest_api.password = 'password';`

You can test the connection by typing: 

`sessionName = 'Peter_MS10_170307_154746_concat';`

`sessions = db_load_sessions('session',sessionName);`

`session = sessions{1};`

There are a couple of database example calls in the Matlab script db_example.m located in the db folder.

To be continued...
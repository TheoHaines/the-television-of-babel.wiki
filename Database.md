# 📂 Creating database file
If you clone or pull the repository from scratch, you will not have a file for the contents of the SQLite database to be stored in. In the `server` directory, create `db.sqlite`. There does not have to be any data written to this file.

# 📊 Configuring tables
At this point, the database will still be empty. Make sure your working directory is the root directory of the project, and run the command `npm run setupdb`. This will invoke an NPM script that will automatically create the necessary tables in the database. It will produce an error if the tables are already present.

# 🛠 Query testing
If you need to execute an SQL query against the database file for testing or debugging purposes, copy `server/test.js` and paste it in the same directory with a new file name. Edit the SQL statement in the script to whatever you want. Now you can just use the node interpreter to run the new script. Make sure you run the script while working at the root directory of the project.
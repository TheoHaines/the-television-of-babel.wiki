# 📬 Fetching source code
It is not a good practice to `git clone` the repository or to download a ZIP thereof manually. Instead, pull the repository's main branch so that you can `git pull` the latest commits from the command-line. Use `cd` to enter an empty directory and run `git init`. Now run `git pull https://github.com/theohaines/the-television-of-babel.git main` to fetch the repository. You can now run that command whenever you need to pull the latest update to live.

# 🌲 Adding environment variables
Create a new file called `.env` and place it in the root directory of the project. Fill the file with the following content:
```env
PORT=80
AUTH=somepassword
```
These keys determine the port the webserver listens on and the password used to login to the admin dashboard.

# 🚀 Running application
To run the application, ensure your working directory is the root directory of the project (the same directory that `package.json` is in) and run the command `npm start`. This invokes an NPM script that runs the web server. The listened-to port is specified in `server/config.json` and can be edited at your discretion. Alternatively you can run `pm2 start server/index.js` if you would like the server to run as a daemon.
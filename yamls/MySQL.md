# MySQL ([View Default MySQL File](files/mysql.yml))
***
## Summary
- [MySQL](#mysql)
- [Language-File](#language-file)
- [Settings](#settings)
- [Notifications](#notifications)
- [Category](#category)
- [Economy](#economy)
- [Alias](#alias)

### MySQL
Basic mysql settings to set the host/port etc.

```yaml
  enabled: false
  host: 'localhost' #The ip/host of the database
  port: 3306 #Default port is 3306
  database: 'root' #The database name to write/read from
  tablePrefix: 'AM_' #Prefix of the table should start with
  username: 'root' #Username of database
  password: 'password' #Password
```

### Timer
Set a timer to automatically download tickets (this adds multi-server compatability)
WARNING: The shorter the delay and the bigger the database, performance might drop!

```yaml
  enabled: false
  ##Amount of time (in minutes) to sync the database (best for multiple servers) 0 will be defaulted to 5!
  time: 5
```

---
### Debug ###
Set whether or not to send MySQL debugging messages to the console  

---
### DownloadOnReload ###
Reload the database/tickets on every reload? "false" by default as large databases can cause lag!  


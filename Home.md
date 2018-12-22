## Restoring from Heroku

**Export:**
```
mongodump -h ds161529.mlab.com:61529 -d heroku_4902f4g7 -u 'heroku_4902f4g7' -p <password from Heroku DB URI env variable> -o data
```

**Import:**
```
mongorestore -h localhost:27017 -d workout-tracker data/heroku_4902f4g7
```
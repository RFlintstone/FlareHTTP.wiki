## Troubleshooting

### The view and/or API routes give a module not enabled error
Make sure to enable the view and API routes respectively through editing the .env file. 
If you want to enable them both it will look something like this:
```
EXPRESS_IP=127.0.0.1
EXPRESS_PORT=8080
VIEW_ENABLED=true    # View is now enabled
API_ENABLED=true     # API is now enabled
```

### I get a 404 error
Make sure the route you are trying to call is spelled correctly by checking https://github.com/RFlintstone/FlareHTTP/wiki/Routes. <br>
If it is spelled correctly try restarting the application or (re)downloading the latest release.
# GET /status

returns
```
{"status":"ok"}
```

# POST /notify

request
```
{
   "title": "<title>",
   "text" : "<text>",
   "id" : "<notification id>",
   "removal": boolean, // is notification removal
   "icon" : "<base64 of png icon>",
}
```
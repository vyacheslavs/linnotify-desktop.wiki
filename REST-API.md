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
   "progress" : 0,
   "progress_max" : 0,
   "progress_indetermined" : true/false,
   "package", "<package name>".
   "icon" : "<base64 of png icon>",
}
```
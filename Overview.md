This describes the resources that make up the PlayChat API v0.1. 

#### Schema ####

All data is sent and received as JSON.

All timestamps are returned in long format:

```
1432441527583
```

#### Authentication ####

Basic Authentication is the way to authenticate through PlayChat API v0.1. Requests that require authentication will return `401 Unauthorized`, instead of `403 Forbidden`, in some places. This is to prevent the accidental leakage of private repositories to unauthorized users.
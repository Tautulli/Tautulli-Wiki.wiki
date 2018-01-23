## The following gives a brief overview of using a few Tautulli API commands to verify connectivity

You can use a browser to run these commands however we recommend using [Postman](https://www.getpostman.com/).

Make sure to use the same hostname or IP address as you have set in the Tautulli Remote app. API endpoint structure can be found [here](https://github.com/JonnyWong16/plexpy/blob/master/API.md).

#### Get Activity
get_activity

Example: http://192.168.10.10/api/v2?apikey=aabbccdd&cmd=get_activity

#### Get Server Friendly Name
get_server_friendly_name

### Testing
Put the full command in your web browser or into postman and make sure your output has a result of success.

Example:

`http://192.168.10.10/api/v2?apikey=aabbccdd&cmd=get_server_friendly_name`

```
{
  "response": {
    "message": null,
    "data": "SERVER NAME",
    **"result": "success"**
  }
}
```
Definition: payload is JSON data that should be sent by the backend to notify users via APNs:

default payload:
```json
{
  "aps": {
    "alert": {
      "title": "Your food is done.",
      "body": "Be careful, it's really hot!"
    }
  }
}
```

for localised push notification:
```json
{
  "aps": {
    "alert": {
      "title-loc-key": "FOOD_ORDERED",
      "loc-key": "FOOD_PICKUP_TIME",
      "loc-args": ["2022-05-02T19:32:41Z"]
    }
  }
}
```

for grouping notifications thread-id parameter can be included in the payload:
```json
{
  "aps": {
    "alert": {
      "title": "Your food is done.",
      "body": "Be careful, it's really hot!",
    },
    "thread-id": "casserole-12345"
  }
}
```
adding a badge:
```json
{
  "aps": {
    "alert": {
        "title": "Your food is done.",
        "body": "Be careful, it's really hot!"
    },
    "badge": 12
  }
}
```
for adding a specific sound:

firstly the name of the sound file to be added filename.caf to your Xcode project and include its name in your payload:
```json
{
  "aps": {
    "alert": {
        "title": "Your food is done.",
        "body": "Be careful, it's really hot!"
    },
    "sound": "filename.caf"
  }
}
```

Critical Alert Sounds
```json
{
  "aps": {
    "alert": {
        "title": "Your food is done.",
        "body": "Be careful, it's really hot!"
    },
    "badge": 12,
    "sound": {
      "critical": 1,
      "name": "filename.caf",
      "volume": 0.75
    }
  }
}
```
Everything outside of the aps key is for your personal use:
```json
{
  "aps": {
    "alert": {
      "title": "Save The Princess!"
    }
  },
  "coords": {
    "latitude": 37.33182,
    "longitude": -122.03118
  }
}
```
As of iOS 13 you are required to specify, in the headers, what type of push notification is being sent. You should specify a value of alert when the delivery of your notification displays an alert, plays a sound or updates the badge. For silent notifications that do not interact with the user you instead specify the value of background.


Adding Priority
The third header you’re likely to use is apns-priority. The default, if not specified, is 10. Specifying a priority of 10 will send the notification immediately, but is only appropriate for notifications which include an alert, sound or badge update.

Any notification which includes the content-available key must specify a priority of 5. Notifications with a priority of 5 might be batched and delivered together at a later point in time.


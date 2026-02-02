# Data Dashboard

For each session within a SIMLET, there are different dashboards that represent real-time tracking data for its activities. The following image shows an example of these dashboards.

<img width="2500" height="750" alt="Simva Data Dashboard" src="https://github.com/user-attachments/assets/6d57c7cf-5e65-496e-944f-56cd6cdd4391" />

In the backend, we track the xAPI traces for the dashboards. For example:
```json
{
  "actor": {
    "account": {
      "homePage" : "...",
      "name" : "fybu"
    }
  },
  "verb": {
    "id": "http://adlnet.gov/exapi/verbs/initialized"
  },
  "object" : {
    "definition" : {
      "type" : "https://w3id.org/xapi/seriousgames/activity-types/level"
    },
    "id" : "..."
  },
  "result" : "...",
  "context": {
	"contextActivities": {
		"category": [{"id": "https://w3id.org/xapi/serious-game"}],
	},
	"registration": "18c01bd5-a384-42ad-a96a-9572d4674b87"
  },
  "id": "ad48cb27-0536-4b22-a0fb-6c4f80c57d5a",
  "timestamp" : "2024-06-09T19:32:57.369Z",
  "stored" : "2024-06-09T19:41:23.456Z"
}
```

In order to distinguish the activity types, we track the "object definition type" in the xAPI traces as shown in the table:
| Activity Type             | Object Definition Type in xAPI Traces                                                                 |
|--------------------------|-----------------------------------------------------------------------------------------------|
| Game-play activity       | `https://w3id.org/xapi/seriousgames/activity-types/serious-game`                                         |
| LimeSurvey activity      | `http://adlnet.gov/expapi/activities/assessment`                                                     |
| Manual Activity          | `http://adlnet.gov/expapi/activities/???`                                                         |


In the following lines, we are defining the visible data on the dashboards with its corresponding tracked xAPI traces.

## Initialized
This represents whether the participant has started the activity or not. Its value could be “true” or “false”. The default value is “false”, and it will become “true” when the participant initialises the activity. 
This means that in the backend the SIMVA server has received an xAPI trace with the verb id:  “http://adlnet.gov/expapi/verbs/initialized". For example:
```json
{
  "actor": {
    "account": {
      "homePage" : "...",
      "name" : "fybu"
    }
  },
  "verb": {
    "id": "http://adlnet.gov/exapi/verbs/initialized"
  },
  "object" : {
    "definition" : {
      "type" : "https://w3id.org/xapi/seriousgames/activity-types/serious-game"
    },
    "id" : "..."
  },
  "context":  {
	"contextActivities": {
		"category": [{"id": "https://w3id.org/xapi/serious-game"}],
	},
	"registration": "18c01bd5-a384-42ad-a96a-9572d4674b87"
  },
  "id": "b9785111-8b19-4193-80a0-48c044846f01",
  "timestamp" : "2024-06-09T19:05:12.245Z",
  "stored" : "2024-06-09T19:06:23.192Z"
}
```

## Progress
This represents the percentage of activity completion. Its value is between 0% and 100% both included. If the activity is not initialized yet, the progress default value is “- “, while if it is initialized but with no progress the progress value is “0%”. If it is fully completed, the progress value is “100%”.
This means that in the backend the SIMVA server has received an xAPI trace with the verb id:  “http://adlnet.gov/expapi/verbs/progressed", and also the result value scaled between 0 and 1 (both included) from the result label shown in the table:
| Activity Type             | Result Label Displayed in xAPI Traces                                                                 |
|--------------------------|-----------------------------------------------------------------------------------------------|
| Game-play activity       | `result.extensions['https://w3id.org/xapi/seriousgames/extensions/progress']`                      |
| LimeSurvey activity      | `result.score.scaled`                                                                            |
| Manual Activity          | `result.score.scaled`                                                                            |

For example:
```json
{
  "actor": {
    "account": {
      "homePage" : "...",
      "name" : "fybu"
    }
  },
  "verb": {
    "id": "http://adlnet.gov/exapi/verbs/progressed"
  },
  "object" : {
    "definition" : {
      "type" : "https://w3id.org/xapi/seriousgames/activity-types/serious-game"
    },
    "id" : "..."
  },
  "result" : {
      "extensions": {
           "https://w3id.org/xapi/seriousgames/extensions/progress": 0.2
      },
  },
  "context":  {
	"contextActivities": {
		"category": [{"id": "https://w3id.org/xapi/serious-game"}],
	},
	"registration": "18c01bd5-a384-42ad-a96a-9572d4674b872"
  },
  "id": "e6eed9de-f68e-4120-8116-758dd2ef244e",
  "timestamp" : "2024-06-09T19:06:21.590Z",
  "stored" : "2024-06-09T19:08:15.186Z"
}
```

## Completed
This represents whether the participant has completed the activity or not. Its value could be “true” or “false”. The default value is “false”, and it will become “true” when the participant completes the activity.
This means that in the backend the SIMVA server has received an xAPI trace with the verb id: “http://adlnet.gov/expapi/verbs/completed", and also the result completion value has to be set to “true”. For example:

```json
{
  "actor": {
    "account": {
      "homePage" : "...",
      "name" : "fybu"
    }
  },
  "verb": {
    "id": "http://adlnet.gov/exapi/verbs/completed"
  },
  "object" : {
    "definition" : {
      "type" : "https://w3id.org/xapi/seriousgames/activity-types/serious-game"
    },
    "id" : "..."
  },
  "result" : {
     "success": true,
     "completion": true
  },
  "context": {
	"contextActivities": {
		"category": [{"id": "https://w3id.org/xapi/serious-game"}],
	},
	"registration": "18c01bd5-a384-42ad-a96a-9572d4674b87"
  },
  "id": "5b35fb12-7ac7-48c7-bba1-9933df95970a",
  "timestamp" : "2024-06-09T19:50:12.621Z",
  "stored" : "2024-06-09T19:53:01.708Z"
}
```

# TO RESUME
| XAPI Verb Name          | XAPI Verb ID                                | Description                                                                 |
|-------------------------|---------------------------------------------|-----------------------------------------------------------------------|
| Initialized              | `http://adlnet.gov/exapi/verbs/initialized`  | Represents whether the participant has started the activity. Value is "true" or "false". Default is "false". |
| Progress                | `http://adlnet.gov/exapi/verbs/progressed`   | Represents the percentage of activity completion [0-100%]. Result value is scaled between 0 and 1 (both included).          |
| Completed               | `http://adlnet.gov/exapi/verbs/completed`   | Represents whether the participant has completed the activity. Value is "true" or "false". Default is "false". |
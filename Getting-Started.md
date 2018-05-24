This guide assumes you are familiar with Bridge, and that you have already followed or are concurrently following the [BridgeWorkerPlatform Getting Started guide](https://github.com/Sage-Bionetworks/BridgeWorkerPlatform/wiki/Getting-Started).

# Bootstrap DynamoDB Tables

You'll need to create the following DynamoDB tables:

* local-(username)-NotificationConfig w/ hash key studyId (string).
* local-(username)-NotificationLog w/ hash key userId (string) and range key notificationTime (number).
* local-(username)-WorkerLog w/ hash key workerId (string) and range key finishTime (number).

The username should match the bridge.user in your BridgeWorkerPlatform.conf file. For example, if your username is DwayneJeng, the DynamoDB table should be called local-DwayneJeng-NotificationConfig (and so forth).

Don't worry about rows or other columns. The worker platform automatically handles an empty table.

# Configuring the Notifications Worker

## Bridge

TODO

## Worker

TODO

# Testing the Notifications Worker

1. Ensure the Bridge Server (and its dependencies such as Redis and MySQL) and the Worker Platform are both running.
2. In the AWS console, go to Simple Queue Service (SQS), select the queue your Worker Platform reads from, and send the following message:

        {
          "service":"ActivityNotificationWorker",
          "body":{
            "studyId":"api",
            "date":"2018-05-05",
            "tag":"manual test"
          }
        }

    "studyId" is the study you want to run the notifications worker on. "date" is the date that you want to be processed. "tag" is descriptive text used for logging purposes.
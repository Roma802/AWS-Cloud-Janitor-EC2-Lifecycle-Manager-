```mermaid
sequenceDiagram
    autonumber

    actor Dev as Developer / User
    participant EC2 as Amazon EC2
    participant CT as AWS CloudTrail
    participant EB_Event as EventBridge (Event Rule)
    participant Tagger as Lambda (cloud-janitor-ec2-tagger)
    participant SNS as Amazon SNS (CloudJanitor-Alerts)
    participant Forwarder as Lambda (telegramforwarder)
    actor TG as Telegram Chat
    participant EB_Cron as EventBridge (Schedule Rule)
    participant AutoStop as Lambda (cloud-janitor-ec2-autostop)
```

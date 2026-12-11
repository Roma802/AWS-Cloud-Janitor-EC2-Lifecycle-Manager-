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

    %% 1. Real-Time Detection
    Dev->>EC2: Launch EC2 Instance (RunInstances)
    EC2->>CT: Log API Event (RunInstances)
    CT->>EB_Event: Stream Event Log
    EB_Event->>Tagger: Trigger on Event Pattern (RunInstances)

    Tagger->>EC2: DescribeInstances (Fetch Tags)
    EC2-->>Tagger: Instance Metadata & Tags

```

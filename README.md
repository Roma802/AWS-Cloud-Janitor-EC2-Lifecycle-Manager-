```mermaid
sequenceDiagram
    autonumber

    box rgb(227,242,253) 1. Real-Time Detection
        actor Dev as Developer / User
        participant EC2 as Amazon EC2
        participant CT as AWS CloudTrail
        participant EB_Event as EventBridge (Event Rule)
        participant Tagger as Lambda (cloud-janitor-ec2-tagger)
    end

    box rgb(232,245,233) 2. Notification Pipeline
        participant SNS as Amazon SNS (CloudJanitor-Alerts)
        participant Forwarder as Lambda (telegramforwarder)
        actor TG as Telegram Chat
    end

    box rgb(255,243,224) 3. Scheduled Enforcement
        participant EB_Cron as EventBridge (Schedule Rule)
        participant AutoStop as Lambda (cloud-janitor-ec2-autostop)
    end

    %% Flow 1: Real-time detection on instance launch
    Dev->>EC2: Launch EC2 Instance (RunInstances)
    EC2->>CT: Log API Event (RunInstances)
    CT->>EB_Event: Stream Event Log
    EB_Event->>Tagger: Trigger on Event Pattern (RunInstances)

    Tagger->>EC2: DescribeInstances (Fetch Tags)
    EC2-->>Tagger: Instance Metadata & Tags

    alt Missing TTL Tag
        Tagger->>EC2: CreateTags (Janitor_Status = Missing_TTL_Warning)
        Tagger->>SNS: Publish Warning Message
        SNS->>Forwarder: Trigger via SNS Subscription
        Forwarder->>TG: Send Telegram Alert (Markdown / HTML)
    else Has TTL Tag
        Note over Tagger: Log TTL info and skip tagging
    end

    %% Flow 2: Scheduled enforcement and stop
    Note over EB_Cron: Periodic Schedule (e.g. every 30m / hourly)
    EB_Cron->>AutoStop: Scheduled Cron Trigger
    AutoStop->>EC2: DescribeInstances (Filter: running)
    EC2-->>AutoStop: List of Running Instances

    loop Evaluate Active Instances
        Note over AutoStop: Check Janitor_Status == Missing_TTL_Warning<br/>and verify grace period<br/>OR parse TTL and compare with current time (UTC)
    end

    alt Non-Compliant / Expired Instances Found
        AutoStop->>EC2: StopInstances (Batch Execution)
        AutoStop->>EC2: CreateTags (Janitor_Status = Stopped_No_TTL / Stopped_TTL_Expired)
        AutoStop->>SNS: Publish Alert Message
        SNS->>Forwarder: Trigger via SNS Subscription
        Forwarder->>TG: Send Telegram Notification
    else Cloud Clean
        Note over AutoStop: No action required
    end
```

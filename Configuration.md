[AlienVault OTX Adapter](#alienvault_otx_adapter)

[MISP Adapter](#misp_adapter)

[Slack Integration](#slack-integration)

[TAXII Client](https://github.com/s-tip/stip-common/wiki/TAXII-Client)

## AlienVault OTX Adapter

This configuration enables RS to collect CTI from AlienVault OTX and automatically create new posts in SNS.

1. Create user accounts at [AlienVault OTX](https://otx.alienvault.com) and get API KEY in advance.

2. Click Configuration -> User in RS menu and Create New User, "alienvault_otx". Don't check "Admin", then click "Create" button.

3. Click Configuration -> Community in RS menu and select Community Configuration, "AlienVault OTX". Then input the following URL into "Webhooks Configuration".

```https://localhost/feeds/webhook/alienvault_otx```

  Then click "Add" button. 

  This setting creates new posts in SNS via webhook when RS receives new STIX from OTX.

4. Click Adapter -> "AlienVault OTX" in RS menu, then
    1. Input your API KEY.
    2. Select the Community as "AlienVault OTX".
    3. Select the Uploader as "alienvault_otx".
    4. Click "Modify" button. Input the time to "From this timedate" field (We recommend 1 week ago), then click "Start".
    5. Click "List" in RS menu and confirm that Seamless - Threat Intelligence Platform receives some STIX from "AlienVault OTX". New posts also appears in SNS by "alienvault_otx" user.
    6. (optional) For automatic/scheduled operation, click "Detail" and create more configuration.

## MISP Adapter

This configuration enables RS to collect CTI from existing [MISP](https://www.misp-project.org/) instance and automatically create new posts in SNS.

1. Create user accounts at MISP and get API KEY (Authkey) in advance.

2. Click Configuration -> User in RS menu and Create New User, "misp". Don't check "Admin", then click "Create" button.

3. Click Configuration -> Community in RS menu and select Community Configuration, "MISP". Then input the following URL into "Webhooks Configuration". 

```https://localhost/feeds/webhook/misp```

Then click "Add" button. 

This setting creates new posts in SNS via webhook when RS receives new STIX from MISP.

4. Click Adapter -> "MISP" in RS menu and 
    1. Input the URL of all events in MISP with JSON query format. 
```http://[your MISP url]/events/xml/download.json```
    2. Input your API KEY.
    3. Input Identity of MISP instance (e.g. my_MISP)
    4. Select the Community as "MISP".
    5. Select the Uploader as "misp". Then click "Modify" button.
    6. Each MISP event has a "Published" field. If you want to import only published event, check "Published Only".
    7. Then click "Modify" button.
    8. Input the time to "Start this date" and "End this date" field, then click "Start".

    (Tips) If you leave the space blank, RS imports all MISP events.

5. Then Click "List" in RS menu and confirm that S-TIP receives some STIX from "MISP".
    New posts also appears in SNS by "misp" user.
    For more MISP information, see the [MISP Automation API](https://github.com/MISP/misp-book/blob/master/automation/README.md)

6. (optional) For automatic/scheduled operation, click "Detail" and create more configuration.

## Slack Integration

If you already use Slack, S-TIP works with your Slack channel.

1. Slack Settings
    1. Create Slack Apps

        Visit https://api.slack.com/apps and click "Create New App", then create a Slack app.

    2. Slack Bot Settings

        Open "Install your app to your workspace" area and click "Permission Scope". Then select "chat:write:bot" on "Select Permission Scopes" in "Scopes" area. Save the changes.

    3. Install to workspace

        Scroll up and click "Install App to Workspace". Slack will provide OAuth Access Token.
        **Note:** This token is NOT required for following step.

    4. Create Bot user
        Clink "Bot Users" in menu. After creating Bot user, Pull down "Add features and functionality" and click "Permissions". And select "chat:write:user". Save the changes.

    5. Reinstall
        Click "Reinstall" from "OAuth & Permission" menu. Take a note the **"Bot User OAuth Token"** for the following step.

    6. Deploy a Slack app on your Slack channel
        On your Slack channel that you want to integrate, Click "Show Channel details" icon. Then pull down "Apps" and add app that you have created above.

2. S-TIP Settings
    1. Log in to S-TIP SNS with admin user.
    2. Click "SNS Configure". Scroll down and input your **Bot User OAuth Token** on "Slack Bot Token" field.
    3. Input channel name on "Slack Bot Channel" that you want to integrate with S-TIP. Private channel is also acceptable. Save the changes.
    4. Scroll up to the top of page and click "Reboot Slack Thread".

3. Running
    1. S-TIP to Slack
 When you create new post on S-TIP, new message appears to your Slack channel.
    2. Slack to S-TIP
 When you create new message on Slack, new post appears to your S-TIP SNS instance.

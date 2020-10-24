> :warning: Warning
>
> Due to protect the talk service of LINE, the software **never** provides any login method, for raising the development threshold.
>
> If you are the developer, we hope you have the sincere spirit only, for improving the Internet, and respect for their hard. :pray: 

## Preparing

+ Copying `config.yaml` from `config.sample.yaml`

+ Following the [guide](#configuring), configure your settings and environment in `config.yaml`.

## Configuring

Star Yuuki BOT never provides any login method for connecting LINE talk service, you need to collect the information required, for continuing.

### Sample config file

This is the required information to boot the software for working correctly, and optional settings can be set by override as `config.py` listed.

```yaml
# Sample Config File for star_yuuki_bot
# Please replace setting options from `libs/config.py`

Yuuki:
  SecurityService: True
  Default_Language: en

LINE:
  Server:
    Host: https://example.com
    Command_Path: /example_path
    LongPoll_path: /example_path

  Account:
    X-Line-Application: LINE_Application_Identification
    X-Line-Access: LINE_Application_AccessKey
    User-Agent: LINE_Application_User-Agent
```

Please make sure all of information above are filled correctly.

## Next

If you are ready, let's [run it up](https://github.com/star-inc/star_yuuki_bot/wiki/Execute-and-Maintain)!
> :warning: Warning
>
> Due to protect the talk service of LINE, the software **never** provides any login method, for raising the development threshold.
>
> If you are the developer, we hope you have the sincere spirit only for improving the Internet, and respect for their hard.

## Preparing

+ Copy `config.yaml` from `config.sample.yaml`

+ Configure your settings and environment in `config.yaml`

## Sample config file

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
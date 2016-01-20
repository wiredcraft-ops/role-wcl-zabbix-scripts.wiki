I added a custom script used for monitoring HTTP response header. It is in `templates/agent/scripts/check_header.py.j2`.

It support features:

- URL with either http (port 80) or https (port 443)
- Define the ip address you connect to using this URL. (similar to editing hosts file)
- Get HTTP response header line and support applying regular expression to it.
- Multiple configuration files can be generated. They are defined in yaml file. Check list `check_header_config_list` in `defaults/main.yml`.

Config items:
check_header_config_list:
- filename: `check_cookie.conf`
- content:
  - url: `https://www.google.com.hk`
  - ip: `127.0.0.1`
  - header_key: `'^Set-Cookie[\w\W]+'`
  - post_data: `a=b&c=d`
  - username: `username`
  - password: `password`

Username / Password can also added to url.

In Zabbix Web UI:

Create new template, for example: `Template HTTP Response Header`
Create item: `check-header[filename]`
Create trigger:
 - name: `Cookie id is the same with last check result.` Expression: `{Template HTTP Response Header:check-header[check_cookie.conf].diff(0)} = 0`
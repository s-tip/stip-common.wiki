# TAXII Client

S-TIP RS runs as a TAXII Client.

This section describes TAXII Client configuration.

## Configuration

1. Log in to RS as admin user.

2. Input "Create or Modify TAXII Client Setting" form.

If S-TIP TAXII Server is running on "10.0.3.100:9000", following is an example:

| field | example |
| ---- | ---- |
|Display Name|Test TAXII Server|
|Protocol Version|1.1|
|Address|10.0.3.100|
|Port|9000|
|Path|/services/poll|
|Collection|my_collection|
|Login ID|admin|
|Login Password|admin|
|Community|Default Community|
|Uploader|admin|

Uncheck "Use Certificate Authentication"/"Use SSL"/"Push on Adding Files".

Login ID/Password are the same as S-TIP RS Login ID/Password.

3. Click "Create or Modify" button.


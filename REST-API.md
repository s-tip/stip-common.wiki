S-TIP RS provides REST API. You can access to STIX (XML or JSON) data via API.

## Requests

| HTTP format | URL | operation |
| ---- | ---- | ---- |
| GET  | /api/v1/stix_files | Get STIX file list. |
| POST | /api/v1/stix_files | Add STIX file. |
| GET  | /api/v1/stix_files/&lt;id&gt; | Get STIX file information specified by **id**. |
| GET  | /api/v1/stix_files/&lt;id&gt;/stix | Get STIX file contents specified by **id**. |
| POST | /api/v1/stix_files_v2/&lt;observed_data_id&gt;/sighting | Add STIXv2 observed data specified by **observed_data_id**. |
| GET  | /api/v1/sns/feeds | Get feed list in S-TIP SNS. |
| GET  | /api/v1/sns/attaches | Get attachment file list in S-TIP SNS. |
| GET  | /api/v1/sns/contents | Get post contents in S-TIP SNS. |

## Example

Python code below **add STIX file** example to S-TIP by following command:

```
$ python post_stix.py https://[s-tip address]/:10001/api/v1/stix_files admin \
 [admin's api key] apt_test /tmp/test.xml
```

```
# -*- coding: utf-8 -*-
import os
import sys
import json
import requests
import argparse

##############################
# post_stix.py
# Add STIX file to S-TIP
##############################
# 1st argument: URL
#  e.g. https://[s-tip address]/:10001/api/v1/stix_files
# 2nd argument: username
#  e.g. admin
# 3rd argument: api_key
#  You can get api_key by clicking "Hello, xxxx" area in S-TIP RS.
# 4th argument: community_name
#  It is necessary to create community above in S-TIP RS in advance.
#  e.g. api_test
#  It is necessary to create community above in S-TIP RS in advance.
# 5th argument: attachment STIX file
#  e.g. /tmp/test.xml
##############################
# option:
#  -p  package name
##############################

if __name__ == '__main__':
    parser = argparse.ArgumentParser(description = 'Post STIX Script')
    parser.add_argument('-p','--package_name',help='package name(option)')
    parser.add_argument('url',help='url')
    parser.add_argument('user_name',help='user name')
    parser.add_argument('apikey',help='apikey')
    parser.add_argument('community_name',help='community name')
    parser.add_argument('attachments',help='attachments file')
    args = parser.parse_args()

    # credential
    headers = {
        'username': args.user_name,
        'apikey': args.apikey,
    }

    # upload info
    data = {
        'community_name' : args.community_name
    }
    if args.package_name is not None:
        data['package_name'] = args.package_name

    # upload file
    files = {}
    files['stix'] = open(args.attachments)

    # send request
    r = requests.post(
        args.url,
        headers=headers,
        data=data,
        files=files,
        verify=False)

    # response analysis
    b = json.loads(r.text)
    if r.status_code != 201:
        print 'Request Failed (%s, %s).' % (r.status_code,b['userMessage'])
        sys.exit(os.EX_UNAVAILABLE)
    else:
        print 'Success!'
        sys.exit(os.EX_OK)
```

## HTTP response (Status Codes)

### 201
API returns 201 code if API execution succeeded.

### Error (Not 201)
Below is status code 500 error example.
```
Request Failed (500, duplicate package_id:s-tip:Package-190a016b-1dfa-4255-be7b-f855a7c0xxxx).
```
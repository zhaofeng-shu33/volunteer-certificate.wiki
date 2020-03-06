To support downloading pictures for admins or end-users, we need to save the image on the private server and save the image path in `data.json`. The image is actually handled by static file server and does not need explicit api.
So we should implement `save image` and `save image path` features.

[current save image](https://github.com/zhaofeng-shu33/volunteer-certificate/blob/master/pic_email.py#L32)

`save image`: do not save to `result.png`, save to `images/[token].png`.

`save image path`: no need to tract the image path directly

How to implement admin check for the api "add new user"

1. First add a configuration key to `config/org.json.config`;

1. then read the configuration file using the function 'utils.py/get_org_config';

1. Finally check it in the function `confirm_admin_token`.

Import picture api: upload one image and write to `pic.png`.

We need to support user list add.
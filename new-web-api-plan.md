To support downloading pictures for admins or end-users, we need to save the image on the private server and save the image path in `data.json`. The image is actually handled by static file server and does not need explicit api.
So we should implement `save image` and `save image path` features.

`save image`: do not save to `result.png`, save to `images/[token].png`.

`save image path`: no need to tract the image path directly
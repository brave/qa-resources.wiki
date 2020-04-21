You can download/view the current staging publisher list from the following URL:

* `https://publishers-staging-distro.basicattentiontoken.org/api/v3/public/channels`

List of publisher/website created by **@laurenwags**:

* `Website` - https://laurenwags.github.io
* `YouTube` - https://www.youtube.com/channel/UCCs7AQEDwrHEc86r0NNXE_A
* `Twitter` - https://twitter.com/bravelaurenwags
* `GitHub` - https://github.com/laurenwags
* `Twitch` - https://www.twitch.tv/laurenwags
* `Reddit` - http://reddit.com/u/beachbum0407
* `Vimeo` - https://vimeo.com/bravelaurenwags

List of publisher/website created by **@kjozwiak**:

* `Website` - https://kjozwiakstaging.github.io

You can also parse through the staging publisher list via the following to get a list of verified publishers:

```curl https://publishers-staging-distro.basicattentiontoken.org/api/v3/public/channels | python -c 'import sys; import json; print [x[0] for x in json.load(sys.stdin) if x[1]]'```
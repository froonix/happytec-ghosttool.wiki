### TOS
...

### Return values / error codes
...

### cURL CLI Example

```bash
curl -i -H "X-Auth-Token: <TOKEN>" --data "<DATA>" \
"https://www.esports.happytec.at/api/<VERSION>/<MODULE>/<METHOD>.<ACTION>"
```
* **TOKEN**: Only for `offline` module!
* **DATA**: URL-encoded array as string

***

* **VERSION**: currently `1.0`
* **MODULE**: such as `offline`, …
* **METHOD**/**ACTION**: e.g. `ghost.get`

```bash
curl -i -H "X-Auth-Token: ..." --data "byID=1003" "https://www.esports.happytec.at/api/1.0/offline/ghost.get"
```
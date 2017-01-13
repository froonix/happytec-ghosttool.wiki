### TOS
...

### Return values / error codes
Any HTTP status code unequal 200 is an error! The delivered content is the error code as string. 1-32 chars, only A-Z, 0-9 and underlines. It's included in the header too.

### cURL CLI Example

```bash
curl -s -i -H "X-Auth-Token: <TOKEN>" --data "<DATA>" \
"https://www.esports.happytec.at/api/<VERSION>/<MODULE>/<METHOD>.<ACTION>"
```
* **TOKEN**: Only for `offline` module!
* **DATA**: URL-encoded array as string

***

* **VERSION**: currently `1.0`
* **MODULE**: such as `offline`, …
* **METHOD**/**ACTION**: e.g. `ghost.get`

```bash
curl -s -i -H "X-Auth-Token: ..." --data "byID=1003" "https://www.esports.happytec.at/api/1.0/offline/ghost.get"
```
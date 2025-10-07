Google provides a additional JSON API at a second endpoint (RFC 8484 DoH is at /dns-query and JSON API is at /resolve). 
| Attribute | Setting | Required |Example | 
|-|-|-|-| 
| method | GET | y | |
| host | cloudflare-dns.com | y | |
| path | /resolve | y | |
| parameter | *name* | y | example.com | |
| parameter | *type* | n | A | |

#### Example with curl
```sh
curl https://8.8.8.8/resolve?name=example.com
```
### References
[JSON API for DoH @Google for Developers](https://developers.google.com/speed/public-dns/docs/doh/json)
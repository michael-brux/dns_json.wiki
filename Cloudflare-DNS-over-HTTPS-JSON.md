Cloudflare Public DNS Resolver 1.1.1.1 supports JSON for dns responses and uses the "**same schema as Google's DNS over HTTPS resolver**".
| Attribute | Setting | Required |Example | 
|-|-|-|-| 
| method | GET | y | |
| host | cloudflare-dns.com | y | |
| path | /query-dns | y | |
| header | accept: application/dns-json | y | |
| parameter | *name* | y | example.com | |
| parameter | *type* | n | A | |

#### Example with curl
```sh
curl --header "accept: application/dns-json" https://1.1.1.1/dns-query?name=example.com
```

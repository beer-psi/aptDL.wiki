# Prerequisites
- Your iDevice's UDID
- `curl`, `grep`
- [Can read URL query strings](https://en.wikipedia.org/wiki/Query_string)
# Dumping cookies
Use the cookies.txt extension (Chrome/Firefox) and dump cookies while logged into your repo

You can dump all cookies, but it's probably best to just dump for the repo's website.
# What these command returns
```
sileo://authentication_success?token=f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2&payment_secret=jr38tgh9t832gew89gt3j8y4hjgmf92r1jt38gfhrq5jtwyhsgfekart0gh9fet8yhrgw89e3qw6h4gfn5ty5hgrfgh34ty5894g
```
What we're interested in is the token, which in this case is `f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2`

# Popular commercial repos
## Chariz
```
curl -X POST -b /path/to/cookies.txt -d "udid=YOUR_DEVICE_UDID" -d "model=YOUR_DEVICE_IDENTIFIER" "https://chariz.com/api/sileo/authenticate?udid=YOUR_DEVICE_UDID&model=YOUR_DEVICE_IDENTIFIER" | grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
```
## Packix
```
curl -v --silent -b /path/to/cookies.txt 'https://repo.packix.com/api/sileo/authenticate_success?udid=YOUR_DEVICE_UDID&model=YOUR_DEVICE_IDENTIFIER' 2>&1 | grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
```
## Twickd
```
curl -b /path/to/cookies.txt "https://repo.twickd.com/authenticate?udid=YOUR_DEVICE_UDID&model=YOUR_DEVICE_IDENTIFIER" | grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
```

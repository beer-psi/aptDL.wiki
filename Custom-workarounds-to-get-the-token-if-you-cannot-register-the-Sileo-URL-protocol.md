# Prerequisites
- Your iDevice's UDID
- `curl`, `grep`
- [Can read URL query strings](https://en.wikipedia.org/wiki/Query_string)
# Dumping cookies
Use the cookies.txt extension (Chrome/Firefox) and dump cookies while logged into your repo in your browser.

You can dump all cookies, but it's probably best to just dump for the repo's website.
# What works (sometimes)
From personal testing, this has worked without issues on Packix and Twickd. Other repos either haven't been tested, or have exceptions listed [here.](#exceptions)
### Setting up variables
<details>
  <summary>bash or zsh</summary>

  ```bash
  UDID="YOUR_DEVICE_UDID"
  MODEL="YOUR_DEVICE_IDENTIFIER"
  USERAGENT="Mozilla/5.0 (iPhone; CPU iPhone OS 13_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.5 Mobile/15E148 Snapchat/10.77.5.59 (like Safari/604.1)"
  COOKIESTXT="/path/to/cookies.txt"
  REPO="YOUR_REPO"
  PAYMENT_ENDPOINT=$(curl "${REPO%/}/payment_endpoint")
  PAYMENT_ENDPOINT=${PAYMENT_ENDPOINT%/}
  ```
</details>

<details>
  <summary>powershell</summary>

  ```powershell
  UDID="YOUR_DEVICE_UDID"
  MODEL="YOUR_DEVICE_IDENTIFIER"
  USERAGENT="Mozilla/5.0 (iPhone; CPU iPhone OS 13_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.5 Mobile/15E148 Snapchat/10.77.5.59 (like Safari/604.1)"
  COOKIESTXT="/path/to/cookies.txt"
  REPO="YOUR_REPO".TrimEnd('/')
  PAYMENT_ENDPOINT=(curl "$REPO/payment_endpoint").TrimEnd('/')
  ```
</details>

### The actual command
```
curl -v -A "$USERAGENT" -b "$COOKIESTXT" "$PAYMENT_ENDPOINT/authenticate?udid=$UDID&model=$MODEL" 2>&1 | \
    grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
```
# What these command returns
```
sileo://authentication_success?token=f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2&payment_secret=jr38tgh9t832gew89gt3j8y4hjgmf92r1jt38gfhrq5jtwyhsgfekart0gh9fet8yhrgw89e3qw6h4gfn5ty5hgrfgh34ty5894g
```
What we're interested in is the token, which in this case is `f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2`
# Exceptions
### Chariz
You need to send a POST request to the authentication URL, this is to simulate pressing the "Link to Sileo" button:
Run the setup block, then this command:
```
curl -X POST -b $COOKIESTXT -d "udid=$UDID" -d "model=$MODEL" "https://chariz.com/api/sileo/authenticate?udid=$UDID&model=$MODEL" | \
    grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
```
Even with the same UDID and model, Chariz returns a new token and invalidates old ones every request, so don't overdo it.
### Dynastic
[The common method](#what-works-sometimes) works, but you need to add your device to Dynastic and give it a name first. I recommend doing this on your actual iDevice, as Dynastic checks for your user agent.

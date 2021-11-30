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
First three commands can be skipped if you are doing multiple runs for different repos in the same shell instance.

Setting the cookiejar's location can also be skip if you dumped all websites and you're logged in to all the repos.
<details>
  <summary>bash/zsh</summary>

  ```bash
  # Copy and paste this verbatim
  USERAGENT="Mozilla/5.0 (iPhone; CPU iPhone OS 13_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.5 Mobile/15E148 (like Safari/604.1)"

  # Your iDevice's UDID, get it from idevice_id or the System Info tweak. You can probably use a fake UDID, but I haven't tested that
  UDID="YOUR_DEVICE_UDID" 
  
  # iPhone10,5 for example
  MODEL="YOUR_DEVICE_IDENTIFIER"

  # Path to the cookiejar you dumped
  COOKIESTXT="/path/to/cookies.txt" 

  # The repo you want to authenticate with, must have "https://" at the start 
  REPO="YOUR_REPO" 

  # Get the repo's API endpoint, don't modify
  PAYMENT_ENDPOINT=$(curl "${REPO%/}/payment_endpoint") 

  # Trim the endpoint URL's trailing forward slash, just copy paste this, don't modify
  PAYMENT_ENDPOINT=${PAYMENT_ENDPOINT%/} 
  ```
</details>

<details>
  <summary>powershell</summary>

  ```powershell
  # Copy and paste this verbatim
  $USERAGENT="Mozilla/5.0 (iPhone; CPU iPhone OS 13_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.5 Mobile/15E148 (like Safari/604.1)"

  # Your iDevice's UDID, get it from idevice_id or the System Info tweak. You can probably use a fake UDID, but I haven't tested that
  $UDID="YOUR_DEVICE_UDID" 

  # iPhone10,5 for example
  $MODEL="YOUR_DEVICE_IDENTIFIER"

  # Path to the cookiejar you dumped before
  $COOKIESTXT="/path/to/cookies.txt"

  # The repo you want to authenticate with, must have "https://" at the start, don't edit out the .TrimEnd('/') part
  $REPO="YOUR_REPO".TrimEnd('/')

  # Get the API's URL and trim any trailing forward slash, copy paste this as-is
  $PAYMENT_ENDPOINT=(curl "$REPO/payment_endpoint").TrimEnd('/')
  ```
</details>

### The actual command
Make a request to the repo's API, then capture the Sileo URL:
<details>
  <summary>bash/zsh</summary>

  ```bash
  curl -v -A "$USERAGENT" -b "$COOKIESTXT" "$PAYMENT_ENDPOINT/authenticate?udid=$UDID&model=$MODEL" 2>&1 | \
      grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
  ```
</details>

<details>
  <summary>powershell</summary>

  ```powershell
  curl -v -A "$USERAGENT" -b "$COOKIESTXT" "$PAYMENT_ENDPOINT/authenticate?udid=$UDID&model=$MODEL" 2>&1 | `
      grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
  ```
</details>


### What these commands return
```
sileo://authentication_success?token=f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2&payment_secret=jr38tgh9t832gew89gt3j8y4hjgmf92r1jt38gfhrq5jtwyhsgfekart0gh9fet8yhrgw89e3qw6h4gfn5ty5hgrfgh34ty5894g
```
What we're interested in is the token, which in this case is `f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2`
# Exceptions
### Chariz
You need to send a POST request to the authentication URL, simulating pressing the "Link to Sileo" button:

Run the setup block, then this command:
<details>
  <summary>bash/zsh</summary>

  ```bash
  curl -X POST -b $COOKIESTXT -d "udid=$UDID" -d "model=$MODEL" "https://chariz.com/api/sileo/authenticate?udid=$UDID&model=$MODEL" | \
      grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
  ```
</details>

<details>
  <summary>powershell</summary>

  ```powershell
  curl -X POST -b $COOKIESTXT -d "udid=$UDID" -d "model=$MODEL" "https://chariz.com/api/sileo/authenticate?udid=$UDID&model=$MODEL" | `
      grep -Eo -m 1 "sileo:\/\/[a-zA-Z0-9.\/?=_%:|&;-]*"
  ```
</details>

Even with the same UDID and model, Chariz returns a new token and invalidates old ones every request, so don't overdo it.
### Dynastic
Login to Dynastic on your iDevice, link the device, give it a name, then run [the common method.](#what-works-sometimes)

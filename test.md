Here is a way to test this works

curl commands
```
curl -s --user 'api:<api_key>' \
  https://api.mailgun.net/v3/<sandbox_domain>/messages \
  -F from='Mailgun Sandbox <postmaster@<sandbox_domain>>' \
  -F to='Foo Bar <Foo.Bar@domain.com>' \
  -F subject='Hello' \
  -F text='Congratulations, you just sent an email with Mailgun! You are truly awesome!' \
```

python script
```python
import os
import requests
def send_simple_message():
  	return requests.post(
  		"https://api.mailgun.net/v3/<sandbox_domain>/messages",
  		auth=("api", os.getenv('API_KEY', '<api_key>')),
  		data={"from": "Mailgun Sandbox <postmaster@<sandbox_domain>>",
			"to": "Foo Bar <Foo.Bar@domain.com>",
  			"subject": "Hello",
  			"text": "Congratulations, you just sent an email with Mailgun! You are truly awesome!"})
```

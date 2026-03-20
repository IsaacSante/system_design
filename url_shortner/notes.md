

# NON FUNCTIONAL REQUIREMENTS

- needs to be fast on redirect (~200ms)
- it needs to ensure uniqueness, one url directs only to one other url
- url setup can be a bit slow people dont need the url redirectly immediatly






# REDIRECTS

HTTP CODE 301
- browser caches redirect adress 

HTTP CODE 302
- browser does not save redirect so you check the server 

For a URl shortner we use 302 to stay in control of the redirect lifecycle

Standard response from a url shortner api:

  Browser sends:   GET /abc123
  Server responds: 302, Location: https://long-url.com



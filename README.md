# Python Requests Library

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=python-requests&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Requests&color=brightgreen" />](https://github.com/topics/requests) [<img src="https://img.shields.io/static/v1?label=&message=Python&color=important" />](https://github.com/topics/python)

- [What is the Python Requests library?](#what-is-the-python-requests-library)

- [Getting started with Requests](#getting-started-with-requests)
- [Python requests: GET](#python-requests-get)
- [Reading responses](#reading-responses)
- [Using Python request headers](#using-python-request-headers)
- [Python requests: POST](#python-requests-post)

- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

The **Requests** module is one widely used to send HTTP requests. It’s a third-party alternative to the standard [urllib](https://docs.python.org/3/library/urllib.html), [urllib2](https://docs.python.org/2/library/urllib2.html), and [urllib3](https://urllib3.readthedocs.io/en/latest/) as they can be confusing and often need to be used together. **Requests** in Python greatly simplifies sending HTTP requests to their destination.

This article gives you an overview of everything you need about Requests.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/python-requests?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877).

## What is the Python Requests library?

Requests is a third-party HTTP client for Python. It wraps the standard library's `urllib` stack behind a small API: one function per HTTP verb, keyword arguments for parameters, headers and bodies, and a response object that exposes the status code, the headers, the raw text and a `.json()` helper.

For web scraping it is usually the first thing in the stack. It fetches the page, and a parser such as Beautiful Soup or lxml takes the HTML from there. Requests speaks HTTP only — it does not run JavaScript — so a page that assembles itself in the browser arrives nearly empty, and sessions, proxies and retries are yours to manage.

This repository covers installation, GET and POST requests, reading responses and sending custom headers. When a target needs rendering, rotation and retries handled for you, [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) returns the finished HTML or structured JSON to the same `requests.get()` call.

## Getting started with Requests

Installing Requests is simple as it can be done through a terminal.  

```shell
$ pip install requests
```

Finally, before beginning to use Requests in any project, the library needs to be imported:

```python
import requests
```

## Python requests: GET

To send a GET request, invoke `requests.get()` in Python and add a destination URL, as follows:  

```python
import requests
requests.get('http://httpbin.org/')
```

GET requests can be sent with specific parameters if required:  

```python
payload = {'key1': 'value1', 'key2': 'value2'}
requests.get('http://httpbin.org/', params=payload)
```

## Reading responses

```python
response = requests.get('http://httpbin.org/')
print(response.status_code)

# OUTPUT: <Response [200]>
```

To read the content of the response, we need to access the text part by using `response.text`:  

```python
print(response.text)
```

Responses can also be decoded to the JSON format:

```python
response = requests.get('http://api.github.com')
print(response.json())
```

## Using Python request headers

Response headers are another important part of the request:  

```python
print(response.headers)
```

You can also send custom Python request headers. To check whether our request header has been sent successfully, we will need to make the call `response.request.headers`:  

```python
import requests

headers = {'user-agent': 'my-agent/1.0.1'}
response = requests.get('http://httpbin.org/', headers=headers)
print(response.request.headers)
```

## Python requests: POST

Sending a POST request is *almost* as simple as sending a GET:  

```python
response = requests.post('https://httpbin.org/post', data = {'key':'value'})
```

The requests library accepts arguments from dictionary objects which can be utilized to send more advanced data:

```python
payload = {'key1': 'value1', 'key2': 'value2'}
response = requests.post('https://httpbin.org/post', data = payload)
```

Requests have an added feature that automatically converts the POST request data into JSON.

```python
import requests

payload = {'key1': 'value1', 'key2': 'value2'}
response = requests.post('https://httpbin.org/post', json = payload)
print(response.json())
```

Alternatively, the *json* library might be used to convert dictionaries into JSON objects:

```python
import json
import requests

payload = {
    'key1': 'value1',
    'key2': 'value2'}
jsonData = json.dumps(payload)
response = requests.post('https://httpbin.org/post', data = jsonData)
print(response.json())
```

If you wish to learn more about Requests, see our [blog post](https://oxylabs.io/blog/python-requests?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Installing and importing | `pip install requests` and the single import the rest of the code needs |
| Sending a GET request | `requests.get()` with and without a query string |
| Reading a response | Status code, `response.text` and `response.json()` |
| Sending request headers | A custom `User-Agent`, and how to confirm what was actually sent |
| Sending a POST request | Form data, dictionaries and JSON bodies |
| Serialising JSON by hand | `json.dumps()` where you need control over the payload |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What is the difference between Requests and urllib?

`urllib`, `urllib2` and `urllib3` are the standard-library HTTP stack, and they often have to be combined to do one job. Requests sits on top of `urllib3` and gives you one call per verb, automatic encoding and decoding, and sessions — the same work in far less code.

### How do I send headers with a request?

Pass a dictionary to the `headers` argument, as in `requests.get(url, headers={'user-agent': 'my-agent/1.0.1'})`. To confirm what was sent rather than what you intended, read `response.request.headers`.

### What is the difference between `data=` and `json=` in a POST?

`data=` sends the payload form-encoded, `json=` serialises the dictionary to JSON and sets the `Content-Type` header for you. Use `json=` for APIs that expect a JSON body.

### How do I use a proxy with Requests?

Pass a `proxies` dictionary with `http` and `https` keys, each holding the proxy URL including credentials. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) use the `pr.oxylabs.io:7777` entry point, and the setup is covered in [integration-python-requests](https://github.com/oxylabs/integration-python-requests).

### Why does the page I fetch look empty?

Because Requests returns exactly what the server sent, and the content you saw in the browser was added by JavaScript afterwards. Either drive a real browser or let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) render the page and hand back the finished HTML.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877)
- [Python Requests](https://oxylabs.io/blog/python-requests?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) — the full write-up
- [integration-python-requests](https://github.com/oxylabs/integration-python-requests) — proxy setup for this library
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-requests&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

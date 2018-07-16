Before you start, you need to have a web server up and running. You can use [Apache][1], [Nginx][2] or [make a google 
search][3].

Clone the project into your working directory.

```bash
git clone git@github.com:Fabstract/Simple-REST-Application.git
```

>Be aware that you need to clone the project into the directory your web server redirects HTTP requests to. Application's entry point is always `public/index.php`.

Now test it with a simple HTTP request.
```bash
curl -i 127.0.0.1/test
```
or if you are using a name server locally
```bash
curl -i yourdomain.postfix/test
```

You should see the following:
```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"success","data":"get"}
```
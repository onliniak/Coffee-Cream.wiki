> Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement to distribution of malware.
> https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

Due to CSP we cannot use inline scripts/styles (<script></script> and/or <style></style>) and we must select trusted domain like our domain or CDNs.

I used 2 inline scripts for buttons, 1 inline script for keyboard navigation, 1 inline style with first-of-view a.k.a. above-the-fold content. Buttons and style I move to external files (now, you will be seen blink site), but keyboard use php code, so I cannot move them, but I can use nonce (whitelist specific scripts/styles).

According to Mozilla, let's say you want to restore inline style.

Change 
~~~ 
function ocean_cream_header()
 ~~~
to 
~~~ function ocean_cream_header()
{echo "<style>here paste code from critical.min.css</style>" 
~~~

Don't work ?

Look at keyboard script, I use here nonce (base64 unique code, do worry ;) atacker know all "secred codes" from browser source). But we imagine ideal world, where secrete is secrete. First of all you must generate your code.

I use linux, so I type in terminal this : 
~~~
echo -n https://github.com/onliniak/ocean-cream/edit/master/functions.php |base64
~~~
Of course, you must change github blah blah blah with random words like TEXTCOWDKDKDK%%&&%idididmumumumumumunsnsns_S_S_S_S_§$$§$§$§$ etc or another random words. 

Console answer me this code 
~~~
aHR0cHM6Ly9naXRodWIuY29tL29ubGluaWFrL29jZWFuLWNyZWFtL2VkaXQvbWFzdGVyL2Z1bmN0
aW9ucy5waHA=
~~~

So I change <script> to <script nonce="aHR0cHM6Ly9naXRodWIuY29tL29ubGluaWFrL29jZWFuLWNyZWFtL2VkaXQvbWFzdGVyL2Z1bmN0aW9ucy5waHA=">.

Do not work ? Now you need to edit .htaccess and insert something like this : 
~~~
Header set Content-Security-Policy "default-src 'self' ;font-src 'self' data: ;script-src 'self' 'nonce-Q29mZmVlIENyZWFtIDRldmVyIGxpZmUgdyBuYXN6eWNoIHNlcmNhY2gu'; block-all-mixed-content;"
~~~

Works ?

Another way is use hash. Let's say you check critical.min.css and see this : 
~~~
article{background-color:#f5f5dc!important;margin:auto;margin-top:1%;max-width:75%;border-radius:25px;padding:2em 4em}.attachment-post-thumbnails{width:80%;height:40%;border:7px #000 double}aside.sidebar{float:left;max-width:25%;margin-top:1%;color:#f5f5f5}aside.sidebar a{color:#f5f5f5}p,li{color:#333;font:500 calc(14px + 0.4vw)/calc(22px + 0.8vw) Raleway,"Nimbus Sans",Helvetica,sans}a{color:#333}div.menu{margin:auto;padding:0;overflow:auto;background-color:#cfb77b}div.menu li{float:left;list-style-type:none}div.menu li a:hover{background-color:#5f9ea0}div.menu li a{display:block;padding:14px 16px;text-decoration:none;color:#000}div.menu ul ul{display:none}div.menu ul li:hover>ul{display:block}a.mobinu{display:none}@media screen and (max-width:999px){div.menu li{width:100%;float:none;padding:0}#mobinu{display:none}a.mobinu{display:block}article{max-width:100%;margin:auto;border-radius:0}}#sidiBer{display:none}.button{background-color:#4CAF50;border:none;color:#fff;padding:15px 32px;text-align:center;text-decoration:none;display:inline-block;font-size:16px}#sidiBer[style*='display: block']~article{margin-left:25%}
~~~

Paste this into https://report-uri.com/home/hash
~~~
Here is your hash value: 'sha256-5KGyryYQJIi2h6CcGFEv4W3CdnN+CpJySuwfbQHjIcA='
~~~
Now, edit .htaccess to something like : 
~~~
style-src 'self' 'sha256-5KGyryYQJIi2h6CcGFEv4W3CdnN+CpJySuwfbQHjIcA='
~~~
For me don't work ... propably type error, but you can try again.
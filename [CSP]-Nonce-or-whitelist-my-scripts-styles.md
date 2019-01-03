According to https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src.

If you want to use CSP, you must whitelist all inline scripts and styles.

First of all we need some bash64 code. I use linux, so I write in terminal 

~~~
echo -n My very very very very hard text TE TE TE TE XT XT XT XT TEXT TEXT TEXT bla bla bla $%$%$%%%$%$%%$%$%$ etc etc |base64
~~~
And output:
~~~
TXkgdmVyeSB2ZXJ5IHZlcnkgdmVyeSBoYXJkIHRleHQgVEUgVEUgVEUgVEUgWFQgWFQgWFQgWFQg
VEVYVCBURVhUIFRFWFQgYmxhIGJsYSBibGEgJCUkJSQlJSUkJSQlJSQlJCUkIGV0YyBldGM=
~~~

So, go to functions.php and find function ocean_cream_footer_scripts() [61 line on Github]
Now edit <script>function mobinu() with <script nonce="
TXkgdmVyeSB2ZXJ5IHZlcnkgdmVyeSBoYXJkIHRleHQgVEUgVEUgVEUgVEUgWFQgWFQgWFQgWFQg
VEVYVCBURVhUIFRFWFQgYmxhIGJsYSBibGEgJCUkJSQlJSUkJSQlJSQlJCUkIGV0YyBldGM=">function mobinu()

Now, we edit .htaccess to 
~~~
Header set Content-Security-Policy "default-src 'self' ;script-src 'nonce-TXkgdmVyeSB2ZXJ5IHZlcnkgdmVyeSBoYXJkIHRleHQgVEUgVEUgVEUgVEUgWFQgWFQgWFQgWFQg
VEVYVCBURVhUIFRFWFQgYmxhIGJsYSBibGEgJCUkJSQlJSUkJSQlJSQlJCUkIGV0YyBldGM='" or anything you want
~~~
Nonces are hide in browser source and must be really unique. 
Analogic you must rewrite function ocean_cream_header() ... and all plugins inline files (with style or script tag), good luck.
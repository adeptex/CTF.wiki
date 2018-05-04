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

# SQL Injection
* [Bypass WAF (OWASP)](https://www.owasp.org/index.php/SQL_Injection_Bypassing_WAF)
* [Bypass WAF](http://raijee1337.blogspot.com.es/2015/05/union-based-sql-injection-waf-bypass.html)
* [Obfuscate and Bypass](https://www.exploit-db.com/papers/17934/)
* [Bypass comma filter](http://zoczus.blogspot.com.es/2013/03/sql-injection-without-comma-char.html)
* [SQLite Injection](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/SQL%20injection/SQLite%20Injection.md)
* [Example 9: GBK charset](https://pentesterlab.com/exercises/web_for_pentester_II/course)
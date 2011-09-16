# Scrapy 0.9 Changes

This section of Scrapy wiki documents all new features and backwards-incompatible changes to Scrapy 0.9.

The numbers in parenthesis (#NNN) reference tickets in the old issue tracker (Trac) available at http://dev.scrapy.org, the numbers like rNNN reference revision in the old Mercurial repo.

## New features and improvements

* Added SMTP-AUTH support to scrapy.mail
* New settings added: `MAIL_USER`, `MAIL_PASS` (r2065 | #149)
* Added new scrapy-ctl view command - To view URL in the browser, as seen by Scrapy (r2039)
* Added web service for controlling Scrapy process (this also deprecates the web console. (r2053 | #167)
* Support for running Scrapy as a service, for production systems (r1988, r2054, r2055, r2056, r2057 | #168)
* Added wrapper induction library (documentation only available in source code for now). (r2011)
* Simplified and improved response encoding support (r1961, r1969)
* Added `LOG_ENCODING` setting (r1956, documentation available)
* Added `RANDOMIZE_DOWNLOAD_DELAY` setting (enabled by default) (r1923, doc available)
* `MailSender` is no longer IO-blocking (r1955 | #146)
* Linkextractors and new Crawlspider now handle relative base tag urls (r1960 | #148)
* Several improvements to Item Loaders and processors (r2022, r2023, r2024, r2025, r2026, r2027, r2028, r2029, r2030)
* Added support for adding variables to telnet console (r2047 | #165)
* Support for requests without callbacks (r2050 | #166)

## API changes

* Change `Spider.domain_name` to `Spider.name` (SEP-012, r1975)
* `Response.encoding` is now the detected encoding (r1961)
* `HttpErrorMiddleware` now returns None or raises an exception (r2006 | #157)
* `scrapy.command` modules relocation (r2035, r2036, r2037)
* Added `ExecutionQueue` for feeding spiders to scrape (r2034)
* Removed `ExecutionEngine` singleton (r2039)
* Ported `S3ImagesStore` (images pipeline) to use boto and threads (r2033)
* Moved module: `scrapy.management.telnet` to `scrapy.telnet` (r2047)

## Changes to default settings

* Changed default SCHEDULER_ORDER to 'DFO' (r1939)

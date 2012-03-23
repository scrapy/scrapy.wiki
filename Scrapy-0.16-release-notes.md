## Scrapy changes

* SitemapSpider: added support for sitemap urls ending in .xml and .xml.gz, even if they advertise a wrong content type ([commit](https://github.com/scrapy/scrapy/commit/10ed28b))
* StackTraceDump extension: also dump trackref live references ([commit](https://github.com/scrapy/scrapy/commit/fe2ce93))
* added `cookiejar` Request meta key to support multiple cookie sessions per spider (see documentation)
* moved and decoupled encoding detection code to `w3lib.encoding`, and ported Scrapy code to use it
* dropped support for Python 2.5. See http://blog.scrapy.org/scrapy-dropping-support-for-python-25
* dropped support for Twisted 2.5
* added `REFERER_ENABLED` setting, to control referer middleware
* changed default user agent to: ``Scrapy/0.15 (+http://scrapy.org)``

## Scrapyd changes

* New API methods:
  * `listjobs.json` to see pending/running/finished jobs
  * `cancel.json` to cancel pending and running jobs
  * see [scrapyd documentation](http://doc.scrapy.org/en/latest/topics/scrapyd.html) for more details
* Items are now stored on disk using feed exports, and accessible through the Scrapyd web interface
* Support making Scrapyd listen into a specific IP address (see `bind_address` option)
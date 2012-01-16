## Scrapy changes

* SitemapSpider: added support for sitemap urls ending in .xml and .xml.gz, even if they advertise a wrong content type ([commit](https://github.com/scrapy/scrapy/commit/10ed28b))

## Scrapyd changes

* New API methods:
  * `listjobs.json` to see pending/running/finished jobs
  * `cancel.json` to cancel pending and running jobs
  * see [scrapyd documentation](http://doc.scrapy.org/en/latest/topics/scrapyd.html) for more details
* Items are now stored on disk using feed exports, and accessible through the Scrapyd web interface
# Scrapy 0.8 Release Notes

This section of Scrapy wiki documents all new features and backwards-incompatible changes to Scrapy 0.8.

The numbers in parenthesis (#NNN) reference tickets in the old issue tracker (Trac) available at http://dev.scrapy.org, the numbers like rNNN reference revision in the old Mercurial repo.

## New features

* Added DEFAULT_RESPONSE_ENCODING setting (r1809)
* Added `dont_click` argument to `FormRequest.from_response()` method (r1813, r1816)
* Added `clickdata` argument to `FormRequest.from_response()` method (r1802, r1803)
* Added support for HTTP proxies (`HttpProxyMiddleware`) (r1781, r1785)
* Offiste spider middleware now logs messages when filtering out requests (r1841)

## Backwards-incompatible changes

* Changed `scrapy.utils.response.get_meta_refresh()` signature (r1804)
* Removed deprecated `scrapy.item.ScrapedItem` class - use `scrapy.item.Item instead` (r1838)
* Removed deprecated `scrapy.xpath` module - use `scrapy.selector` instead. (r1836)
* Removed deprecated `core.signals.domain_open` signal - use `core.signals.domain_opened` instead (r1822)
* `log.msg()` now receives a `spider` argument (r1822)
  * Old domain argument has been deprecated and will be removed in 0.9. For spiders, you should always use the `spider` argument and pass spider references. If you really want to pass a string, use the `component` argument instead.
* Changed core signals `domain_opened`, `domain_closed`, `domain_idle`
* Changed Item pipeline to use spiders instead of domains
 *  The `domain` argument of  `process_item()` item pipeline method was changed to  `spider`, the new signature is: `process_item(spider, item)` (r1827 | #105)
 * To quickly port your code (to work with Scrapy 0.8) just use `spider.domain_name` where you previously used `domain`.
* Changed Stats API to use spiders instead of domains (r1849 | #113)
 * `StatsCollector` was changed to receive spider references (instead of domains) in its methods (`set_value`, `inc_value`, etc).
 * added `StatsCollector.iter_spider_stats()` method
 * removed `StatsCollector.list_domains()` method
 * Also, Stats signals were renamed and now pass around spider references (instead of domains). Here's a summary of the changes:
 * To quickly port your code (to work with Scrapy 0.8) just use `spider.domain_name` where you previously used `domain`. `spider_stats` contains exactly the same data as `domain_stats`.
* `CloseDomain` extension moved to `scrapy.contrib.closespider.CloseSpider` (r1833)
 * Its settings were also renamed:
  * `CLOSEDOMAIN_TIMEOUT` to `CLOSESPIDER_TIMEOUT`
  * `CLOSEDOMAIN_ITEMCOUNT` to `CLOSESPIDER_ITEMCOUNT`
* Removed deprecated `SCRAPYSETTINGS_MODULE` environment variable - use `SCRAPY_SETTINGS_MODULE` instead (r1840)
* Renamed setting: `REQUESTS_PER_DOMAIN` to `CONCURRENT_REQUESTS_PER_SPIDER` (r1830, r1844)
* Renamed setting: `CONCURRENT_DOMAINS` to `CONCURRENT_SPIDERS` (r1830)
* Refactored HTTP Cache middleware
* HTTP Cache middleware has been heavilty refactored, retaining the same functionality except for the domain sectorization which was removed. (r1843 )
* Renamed exception: `DontCloseDomain` to `DontCloseSpider` (r1859 | #120)
* Renamed extension: `DelayedCloseDomain` to `SpiderCloseDelay` (r1861 | #121)
* Removed obsolete `scrapy.utils.markup.remove_escape_chars` function - use `scrapy.utils.markup.replace_escape_chars` instead (r1865)

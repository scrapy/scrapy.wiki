This document summarizes the changes introduced in Scrapy 0.14.

Numbers like `rNNNN` refer to the revision number of the change in the old Mercurial repo, before Scrapy moved to git.

 * added `-o` option to `scrapy crawl`, a shortcut for dumping scraped items into a file (or standard output using `-`)
 * removed `CONCURRENT_SPIDERS` setting (use scrapyd maxproc instead) (r2789)
 * Added support for passing custom settings to Scrapyd `schedule.json` api (r2779, r2783)
 * Removed (undocumented) spider context extension (from scrapy.contrib.spidercontext) (r2780)
 * New `ChunkedTransferMiddleware` (enabled by default) to support [http://en.wikipedia.org/wiki/Chunked_transfer_encoding chunked transfer encoding] (r2769)
 * Add boto 2.0 support for S3 downloader handler (r2763)
 * Added [http://docs.python.org/library/marshal.html marshal] to formats supported by feed exports (r2744)
 * In errbacks, requests are now sent in `failure.request` attribute (r2738)
 * New persistent scheduler that stores requests on disk, allowing to suspend and resume crawls (r2737)
 * Big downloader refactoring to support per domain/ip concurrency limits (r2732)
   * `CONCURRENT_REQUESTS_PER_SPIDER` setting has been deprecated and replaced by:
     * `CONCURRENT_REQUESTS`, `CONCURRENT_REQUESTS_PER_DOMAIN`, `CONCURRENT_REQUESTS_PER_IP`
   * check the documentation for more details
 * Added builtin caching DNS resolver (r2728)
 * Renamed attributes of core components: downloader.sites -> downloader.slots, scraper.sites -> scraper.slots (r2717, r2718)
 * Moved Amazon AWS-related components/extensions (SQS spider queue, SimpleDB stats collector) to a separate project: [https://github.com/scrapinghub/scaws scaws] (r2706, r2714)
 * Moved spider queues to scrapyd: `scrapy.spiderqueue` -> `scrapyd.spiderqueue` (r2708)
 * Moved sqlite utils to scrapyd: `scrapy.utils.sqlite` -> `scrapyd.sqlite` (r2781)
 * Real support for returning iterators on `start_requests()` method. The iterator is now consumed during the crawl when the spider is getting idle (r2704)
 * Removed support for passing urls to `scrapy crawl` command (use `scrapy parse` instead) (r2704)
 * Removed deprecated Execution Queue (r2704)
 * Added `REDIRECT_ENABLED` setting to quickly enable/disable the redirect middleware (r2697)
 * Added `RETRY_ENABLED` setting to quickly enable/disable the retry middleware (r2694)
 * Added `CloseSpider` exception to manually close spiders (r2691)
 * Improved encoding detection by adding support for HTML5 meta charset declaration (r2690)
 * Refactored close spider behavior to wait for all downloads to finish and be processed by spiders, before closing the spider (r2688)
 * Added `SitemapSpider` (see documentation in Spiders page) (r2658)
 * Added `LogStats` extension for periodically logging basic stats (like crawled pages and scraped items) (r2657)
 * Make handling of gzipped responses more robust (#319, r2643). Now Scrapy will try and decompress as much as possible from a gzipped response, instead of failing with an `IOError`.
 * Completely removed scheduler middleware to simplify architecture. Duplicates filter is now done in the scheduler itself, using the same dupe fltering class as before (`DUPEFILTER_CLASS` setting) (r2640)
 * Scheduler refactoring to support persistence in the future by removing deferred stored along with request (r2640)
 * Simplified !MemoryDebugger extension to use stats for dumping memory debugging info (r2639)
 * Added new command to edit spiders: ``scrapy edit`` (r2636) and `-e` flag to `genspider` command that uses it (r2653)
 * Removed experimental crawlspider v2 (r2632)
 * Merged item passed and item scraped concepts, as they have often proved confusing in the past. This means: (r2630)
   * original item_scraped signal was removed
   * original item_passed signal was renamed to item_scraped
   * old log lines `Scraped Item...` were removed
   * old log lines `Passed Item...` were renamed to `Scraped Item...` lines and downgraded to `DEBUG` level
 * Renamed setting `CLOSESPIDER_ITEMPASSED` to `CLOSESPIDER_ITEMCOUNT` (r2655). Backwards compatibility kept.
 * Changed default representation of items to pretty-printed dicts. (r2631). This improves default logging by making log more readable in the default case, for both Scraped and Dropped lines.
 * Added `spider_error` signal (r2628)
 * Added `COOKIES_ENABLED` setting (r2625)
 * Removed support for default field values in Scrapy items (r2616)
 * Some link extractor improvements (see r2611)
 * Stats are now dumped to Scrapy log (default value of `STATS_DUMP` setting has been changed to `True`). This is to make Scrapy users more aware of Scrapy stats and the data that is collected there.
 * Added support for dynamically adjusting download delay and maximum concurrent requests (r2599)
 * Removed googledir project from `examples/googledir`. There's now a new example project called `dirbot` available on github: https://github.com/scrapy/dirbot
 * Reduced Scrapy codebase by striping part of Scrapy code into two new libraries:
   * [http://https://github.com/scrapy/w3lib w3lib] (several functions from `scrapy.utils.{http,markup,multipart,response,url}`, done in r2584)
   * [https://github.com/scrapy/scrapely scrapely] (was `scrapy.contrib.ibl`, done in r2586)
 * Added new DBM HTTP cache storage backend (r2576)
 * Added `listjobs.json` API to Scrapyd (r2571)
 * `CsvItemExporter`: added `join_multivalued` parameter (r2578)
 * Removed unused function: `scrapy.utils.request.request_info()` (r2577)
 * Added namespace support to `xmliter_lxml` (r2552)
 * Improved cookies middleware by making `COOKIES_DEBUG` nicer and documenting it (r2579)
 * Small refactoring to  IBL library (`scrapy.contrib.ibl`)
 * Some Scrapyd bug fixes

For more changes and bug fixes not included here see also the [query:status=closed&milestone=0.14 list of tickets closed for Scrapy 0.14].

# Scrapy 0.10 Release Notes

This document summarizes the changes introduced in Scrapy 0.10.

The numbers in parenthesis (#NNN) reference tickets in the old issue tracker (Trac) available at http://dev.scrapy.org

## New features and improvements

 * New Scrapy service called ``scrapyd`` for deploying Scrapy crawlers in production (#218) (documentation available)
 * Simplified Images pipeline usage which doesn't require subclassing your own images pipeline now (#217)
 * Scrapy shell now shows the Scrapy log by default (#206)
 * Refactored execution queue in a common base code and pluggable backends called "spider queues" (#220)
 * New persistent spider queue (based on SQLite) (#198), available by default, which allows to start Scrapy in server mode and then schedule spiders to run.
 * Added documentation for Scrapy command-line tool and all its available sub-commands. (documentation available)
 * Feed exporters with pluggable backends (#197) (documentation available)
 * Deferred signals (#193)
 * Added two new methods to item pipeline open_spider(), close_spider() with deferred support (#195)
 * Support for overriding default request headers per spider (#181)
 * Replaced default Spider Manager with one with similar functionality but not depending on Twisted Plugins (#186)
 * Splitted Debian package into two packages - the library and the service (#187)
 * Scrapy log refactoring (#188)
 * New extension for keeping persistent spider contexts among different runs (#203)
 * Added `dont_redirect` request.meta key for avoiding redirects (#233)
 * Added `dont_retry` request.meta key for avoiding retries (#234)

## Command-line tool changes

 * New `scrapy` command which replaces the old `scrapy-ctl.py` (#199)
   * there is only one global `scrapy` command now, instead of one `scrapy-ctl.py` per project
   * Added `scrapy.bat` script for running more conveniently from Windows
 * Added bash completion to command-line tool (#210)
 * Renamed command `start` to `runserver` (#209)

## API changes

 * `url` and `body` attributes of Request objects are now read-only (#230)
 * `Request.copy()` and `Request.replace()` now also copies their `callback` and `errback` attributes (#231)
 * Removed !UrlFilterMiddleware from `scrapy.contrib` (already disabled by default) - see this snippet for a replacement: http://snippets.scrapy.org/snippets/12/
 * Offsite middelware doesn't filter out any request coming from a spider that doesn't have a allowed_domains attribute (#225)
 * Removed Spider Manager `load()` method. Now spiders are loaded in the constructor itself.
 * Changes to Scrapy Manager (now called "Crawler"):
   * `scrapy.core.manager.ScrapyManager` class renamed to `scrapy.crawler.Crawler`
   * `scrapy.core.manager.scrapymanager` singleton moved to `scrapy.project.crawler`
 * Moved module: `scrapy.contrib.spidermanager` to `scrapy.spidermanager`
 * Spider Manager singleton moved from `scrapy.spider.spiders` to the `spiders` attribute of `scrapy.project.crawler` singleton.
 * moved Stats Collector classes: (#204)
   * `scrapy.stats.collector.StatsCollector` to `scrapy.statscol.StatsCollector`
   * `scrapy.stats.collector.SimpledbStatsCollector` to `scrapy.contrib.statscol.SimpledbStatsCollector`
 * default per-command settings are now specified in the `default_settings` attribute of command object class (#201)
 * changed arguments of Item pipeline `process_item()` method from `(spider, item)` to `(item, spider)`
   * backwards compatibility kept (with deprecation warning)
 * moved `scrapy.core.signals` module to `scrapy.signals`
   * backwards compatibility kept (with deprecation warning)
 * moved `scrapy.core.exceptions` module to `scrapy.exceptions`
   * backwards compatibility kept (with deprecation warning)
 * added `handles_request()` class method to `BaseSpider`
 * dropped `scrapy.log.exc()` function (use `scrapy.log.err()` instead)
 * dropped `component` argument of `scrapy.log.msg()` function
 * dropped `scrapy.log.log_level` attribute
 * Added `from_settings()` class methods to Spider Manager, and Item Pipeline Manager

## Changes to settings

 * Added `HTTPCACHE_IGNORE_SCHEMES` setting to ignore certain schemes on !HttpCacheMiddleware (#225)
 * Added `SPIDER_QUEUE_CLASS` setting which defines the spider queue to use (#220)
 * Added `KEEP_ALIVE` setting (#220)
 * Removed `SERVICE_QUEUE` setting (#220)
 * Removed `COMMANDS_SETTINGS_MODULE` setting (#201)
 * Renamed `REQUEST_HANDLERS` to `DOWNLOAD_HANDLERS` and make download handlers classes (instead of functions)
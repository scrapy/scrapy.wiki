# Scrapy 0.12 Release Notes

This document summarizes the changes introduced in Scrapy 0.12.

The numbers in parenthesis (#NNN) reference tickets in the old issue tracker (Trac) available at http://dev.scrapy.org

## New features and improvements

 * Passed item is now sent in the `item` argument of the `item_passed` signal (#273)
 * Added verbose option to `scrapy version` command, useful for bug reports (#298)
 * HTTP cache now stored by default in the project data dir (#279)
 * Added project data storage directory (#276, #277)
 * Documented file structure of Scrapy projects (see command-line tool doc)
 * New lxml backend for XPath selectors (#147)
 * Per-spider settings (#245)
 * Support exit codes to signal errors in Scrapy commands (#248)
 * Added `-c` argument to `scrapy shell` command
 * Made `libxml2` optional (#260)
 * New `deploy` command (#261)
 * Added `CLOSESPIDER_PAGECOUNT` setting (#253)
 * Added `CLOSESPIDER_ERRORCOUNT` setting (#254)

## Scrapyd changes

 * Scrapyd now uses one process per spider
 * It stores one log file per spider run, and rotate them keeping the lastest 5 logs per spider (by default)
 * A minimal web ui was added, available at http://localhost:6800 by default
 * There is now a `scrapy server` command to start a Scrapyd server of the current project

## Changes to settings

 * added `HTTPCACHE_ENABLED` setting (False by default) to enable HTTP cache middleware
 * changed `HTTPCACHE_EXPIRATION_SECS` semantics: now zero means "never expire".

## Deprecated/obsoleted functionality

 * Deprecated `runserver` command in favor of `server` command which starts a Scrapyd server. See also: Scrapyd changes
 * Deprecated `queue` command in favor of using Scrapyd `schedule.json` API. See also: Scrapyd changes
 * Removed the !LxmlItemLoader (experimental contrib which never graduated to main contrib)

Google Summer of Code 2014 - Ideas
==================================

.. contents::

Guidelines
==========

Scrapy and Google Summer of Code
--------------------------------

Scrapy is a very popular web crawling and scraping framework for Python (top 10th most trending Python project on Github) used to write spiders for crawling and extracting data from websites. Scrapy has a healthy and active community, and it's applying for its first Google Summer of Code in 2014.

Information for Students
------------------------

If you're interested in participating in GSoC 2014 as a student, you should join the `scrapy-users`_ mailing list and post your questions or ideas there.

You can also join the **#scrapy** IRC channel at **Freenode** to chat with other Scrapy users & developers.
You can `join using the web browser <http://webchat.freenode.net/?channels=scrapy>`_ or any IRC client.

All Scrapy development happens at `GitHub Scrapy repo`_.

.. _scrapy-users: https://groups.google.com/d/forum/scrapy-users
.. _GitHub Scrapy repo: https://github.com/scrapy/scrapy

Ideas
=====

Your own idea
-------------

Please submit your own idea following this template, keeping in mind `these guidelines`_.

.. _these guidelines: http://en.flossmanuals.net/GSoCMentoring/making-your-ideas-page/

====================  =================================
Brief explanation
Expected results
Required skills
Difficulty level      Easy, Intermediate or Advanced
Mentor(s)
====================  =================================

Simplified Scrapy framework add-ons
-----------------------------------

====================  =================================
Brief explanation     A unified and simplified way to hook up functionality without dealing with middlewares, pipelines or individual components
Expected results      The add-ons functionality implemented as described in `SEP-021`_.
Required skills       Python, general understanding of Scrapy extensions desirable but not required
Difficulty level      Easy
Mentor(s)             Pablo Hoffman
====================  =================================

.. _SEP-021: https://github.com/scrapy/scrapy/blob/master/sep/sep-021.rst

Scrapy Core API cleanup & per-spider settings
---------------------------------------------

====================  =================================
Brief explanation     Finish core API cleanup and native support for per-spider settings
Expected results      Core API implemented, documented and tested, as documented in `SEP-019`_
Required skills       Python, API design
Difficulty level      Advanced
Mentor(s)             Pablo Hoffman, Nicolas Ramirez
====================  =================================

.. _SEP-019: https://github.com/scrapy/scrapy/blob/master/sep/sep-019.rst

This task will involve some refactoring, keeping backwards compatibility for the most popular features.

Python 3 support
----------------

====================  ===========
Brief explanation     Add Python 3.3 support to Scrapy, keeping 2.7 compatibility
Expected results      Scrapy testing suite should pass most tests and basic spider should work under Python 3.3, at least on Linux (ideally also on Mac/Windows).
Required skills       Python 2 & 3, Testing, Communication skills
Difficulty level      Advanced
Mentor(s)             Mikhail Korobov
====================  ===========

The main challenge with this task is that Twisted (a library that Scrapy is built upon) does not yet support Python 3, and Twisted is quite large. However, Scrapy only uses a (very small) subset of its functoinality. Students working on this task should be prepared to port (or drop) certain parts of Twisted that do not yet support Python 3.

HTTP API for Scrapy spiders
---------------------------

=====================  ==========
Brief explanation      Write an HTTP API that wraps any Scrapy spider, it should accept Requests, execute them in Scrapy, and return data extracted by the spider.
Expected results       Working server, Twisted API, docs and tests.
Required skills        Python, Twisted, Scrapy
Difficulty level       Intermediate
Mentor(s)              Shane Evans
=====================  ==========

Scrapy supports crawling in batch mode very well, i.e. a long running process starting from seed requests, extracting and following links and exporting data. Sometimes users would like to reuse the same code to extract interactively. This project provides an API to support this usage and allows scrapy extraction code to be reused from other applications.

Better IPython integration
--------------------------

====================  ===========
Brief explanation     Create a better UI for developing Scrapy spiders using IPython
Expected results      IPython extension for visual development of Scrapy spiders
Required skills       Python, JavaScript, HTML, Interface Design, Security
Difficulty level      Intermediate
Mentor(s)             Mikhail Korobov, Shane Evans
====================  ===========

Mikhail:
  develop IPython + Scrapy layer. It is possible to dislpay the HTML page inline in console, provide some interactive widgets and run Python code against the results. IPython 2.0 release is not too far away, and it should provide a standard protocol for such things.

* An old, hacky an insecure demo: http://nbviewer.ipython.org/gist/kmike/9001574

Profiling Scrapy
----------------

====================  ===========
Brief explanation     Develop more comprehensive benchmarks. Profile and address CPU bottlenecks found. Address both known memory inefficiencies (which will be provided) and new ones uncovered.
Expected results      Reusable benchmarks, measureable performance improvements.
Required skills       Python, Profiling, Algorithms and Data Structures
Difficulty level      Advanced
Mentor(s)             Mikhail Korobov, Daniel Graña, Shane Evans
====================  ===========

Support for spiders in other languages
--------------------------------------

====================  ===========
Brief explanation     A project that allows users to define a Scrapy spider by creating a stand alone script or executable
Expected results      Demo spiders in a programming languge other than Python, documented API and tests.
Required skills       Python and other programming language
Difficulty level      Intermediate
Mentor(s)             Shane Evans
====================  ===========

Scrapy has a lot of useful functionality not available in frameworks for other programming languages. The goal of this project is to allow developers to write spiders simply and easily in any programming language, while permitting Scrapy to manage concurrency, scheduling, item exporting, caching, etc. This project takes inspiration from `hadoop streaming`_, a utility allowing hadoop mapreduce jobs to be written in any language.

This task will involve writing a Scrapy spider that forks a process and communicates with it using a protocol that needs to be defined and documented. It should also allow for crashed processes to be restarted without stopping the crawl.

Stretch goals:

* Library support in python and another language. This should make writing spiders similar to how it is currently done in Scrapy
* Recycle spiders periodically (e.g. to control memory usage)
* Use multiple cores by forking multiple processes and load balancing between them.

.. _hadoop streaming: http://hadoop.apache.org/docs/stable1/streaming.html

Improve Scrapyd web UI
----------------------

====================  =========================
Brief explanation     Make Scrapyd web UI more elegant and powerful
Expected results      A web UI that is pleasant and efficient to use. It should allow browsing scraped items and logs using.
Required skills       Python, Javascript, HTML/CSS
Difficulty level      Intermediate
Mentor(s)             Pablo Hoffman
====================  =========================

Scrapy integration tests
------------------------

====================  ======================
Brief explanation     Add integration tests for different networking scenarios 
Expected results      Be able to tests from vertical to horizontal crawling against websites in same and different ips respecting throttling and handling timeouts, retries, dns failures. It must be simple to define new scenarios with predefined components (websites, proxies, routers, injected error rates)
Required skills       Python, Networking and Virtualization
Mentor(s)             Daniel Graña
====================  ======================

New HTTP1.1 download handler
----------------------------

====================  ======================
Brief explanation     Replace current HTTP1.1 downloader handler with a in-house solution easily customizable to crawling needs.
Expected results      A HTML parser that degrades nicely to `parse invalid responses`_, filtering out the `offending headers`_ and `cookies`_ as browsers does. It must be able to avoid downloading responses bigger than a `size limit`_, it can be configured to `throttle bandwidth`_ used per download, and if there is enough time it can lay out the interface to `response streaming`_
Required skills       Python, Twisted and HTTP protocol
Mentor(s)             Daniel Graña
====================  ======================

.. _parse invalid responses: https://github.com/scrapy/scrapy/issues/345
.. _offending headers: https://github.com/scrapy/scrapy/issues/210
.. _cookies: https://github.com/scrapy/scrapy/issues/355
.. _size limit: https://github.com/scrapy/scrapy/issues/336
.. _throttle bandwidth: https://github.com/scrapy/scrapy/issues/157
.. _response streaming: https://github.com/scrapy/scrapy/issues/440

Current HTTP1.1 download handler depends on code shipped with Twisted that is not easily extensible by us, we ship twisted code under `scrapy.xlib.tx` to support running Scrapy in older twisted versions for distributions that doesn't ship uptodate Twisted packages. But this is an ongoing cat-mouse game, the http download handler is an essential component of a crawling framework and having no control over its release cycle leaves us with code that is hard to support.

The idea of this task is to depart from current Twisted code looking for a design that can cover current and future needs taking in count the goal is to deal with websites that doesn't follow standards to the letter.   

New Scrapy signal dispatching
-----------------------------

====================  ======================
Brief explanation     Profile and look for alternatives to the backend of our signal dispatcher based on `pydispatcher`_ lib.
Expected results      The new signal dispatching implemented, documented and tested, with backwards compatibility support.
Required skills       Python
Difficulty level      Intermediate
Mentor(s)             Daniel Graña
====================  ======================

Django moved out of pydispatcher by simplifying the api and improving its signal dispatching performance long time ago. `Scrapy issue #8 <https://github.com/scrapy/scrapy/issues/8>`_

.. _pydispatcher: http://pydispatcher.sourceforge.net/

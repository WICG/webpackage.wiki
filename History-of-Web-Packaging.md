Roughly:

1. 2006: The Web Application Formats (WAF) Working Group publishes [Web Applications Packaging Format Requirements ](https://www.w3.org/TR/2006/WD-WAPF-REQ-20060821/). Subsequent work forgets about this document and doesn't consult or reference it.
1. 2014: W3C TAG designs a format similar to `multipart/*` MIME to make it possible to bundle several resources together: https://www.w3.org/TR/2015/WD-web-packaging-20150115/
1. Late 2016: Chrome's emerging-markets team proposes to expand the spec to work for peer-to-peer sharing and content distribution, by adding an index, sub-packages, and signatures: https://github.com/WICG/webpackage/blob/@{2016-11-02}/README.md
1. 2017-03: jyasskin moves the package structure from `multipart/*` to a binary format: https://github.com/WICG/webpackage/blob/@{2017-03-30}/README.md. Authors sign a list of hashes of package resources plus version constraints on sub-packages.
1. 2017-07: Packages presented to [IETF99](https://youtu.be/GFl1Y7_7Cqw?t=311), with https://tools.ietf.org/html/draft-yasskin-dispatch-web-packaging-00.
1. 2017-07: W3C TAG [recommends](https://www.w3.org/2001/tag/doc/distributed-content/) that syndicated content systems like AMP adopt Web Packaging.
1. 2017-08: A [use cases](https://tools.ietf.org/html/draft-yasskin-webpackage-use-cases-00) document is published, and the design is split into [signed single responses](https://tools.ietf.org/html/draft-yasskin-http-origin-signed-responses-00) and "bundles". This loses the ability to require that different resources have compatible versions.
1. 2018-01: Safari [expresses concern](https://twitter.com/othermaciej/status/951001352347402240), and Mozilla [expresses opposition](https://github.com/mozilla/standards-positions/issues/29) to the plans.
1. 2018 March-October: [W3C TAG review](https://github.com/w3ctag/design-reviews/issues/235)
1. 2019-03: Chrome ships the "b3" version of signed exchanges.

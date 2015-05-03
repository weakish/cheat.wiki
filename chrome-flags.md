- [Disable hyperlink auditing][link-auditing]
  Disable sending hyperlink auditing pings. It protects privacy, saves bandwidth and helps reducing server load.
- [Reduce default 'referer' header granularity.][shorten-referer]
  If a page hasn't set an explicit referrer policy, setting this flag will reduce the amount of information in the 'referer' header for cross-origin requests.
- [Enable Download Resumption][resume-download]
  Allow downloads that have been interrupted to be continued or restarted, using the Resume context menu item.
- [Enable SPDY Protocol][spdy]
  SPDY lets your browser request and download more data at the same time, which makes everything faster.
- [Enable Offline Auto-Reload Mode][auto-reload]
  Pages that fail to load while the browser is offline will be auto-reloaded when the browser is online again.
- [Enable Offline Load Stale Button][stale]
  When a page fails to load, if a stale copy of the page exists in the browser, a button will be presented to allow the user to load that stale copy.
- [Simple Cache for HTTP][simple-cache]
  The Simple Cache for HTTP is a new cache. It relies on the filesystem for disk space allocation.
  It reduce the amount of time it takes to re-validate cached files in your browser.
- [Enable TCP Fast Open][tcp-fast-open]
  It allows your browser to send additional data during the initial SYN connection (first part of TCP handshake), eliminating 1 round trip of TCP connection.
- [Ignore autocomplete='off' (Autofill)][autocomplete]
  Ignore autocomplete='off' for forms that Chrome can Autofill with credit card or address data.
- [Enables the website settings manager][website-settings]
  In 'Web content' you can manage location, media and notifications permissions on a per website basis.
- [Enable tab audio muting UI control][mute-tab]
  The audio indicators in the tab strip double as tab audio mute controls.
  This also adds commands in the tab context menu for quickly muting multiple selected tabs.


[link-auditing]: chrome://flags/#disable-hyperlink-auditing
[resume-download]: chrome://flags/#enable-download-resumption
[spdy]: chrome://flags/#enable-spdy4
[auto-reload]: chrome://flags/#enable-offline-auto-reload
[stale]: chrome://flags/#enable-offline-load-stale-cache
[simple-cache]: chrome://flags/#enable-simple-cache-backend
[tcp-fast-open]: chrome://flags/#enable-tcp-fast-open
[autocomplete]: chrome://flags/#ignore-autocomplete-off-autofill
[shorten-referer]: chrome://flags/#reduced-referrer-granularity
[website-settings]: chrome://flags/#enable-website-settings-manager
[mute-tab]: chrome://flags/#enable-tab-audio-muting

# JavaScript rendering

Compiled 2026-08-14 and corrected since. Every claim carries the date its quote was true; search engines change their documentation without announcing it.

## Summary

Written from the claims below and checked against them.

Google Search renders JavaScript with an evergreen headless Chromium, and a Vercel study on nextjs.org from April 1 to April 30 2024 found that 100% of HTML pages excluding status code errors and non-indexable pages resulted in full-page renders, with a median rendering delay of 10 seconds. Google Search does not render JavaScript from blocked files or blocked pages, and pages with noindex meta tags in the initial HTML response are not rendered; client-side removal of noindex tags is not effective. AppleBot also renders JavaScript through a browser-based crawler, but not all bots run JavaScript: Vercel's analysis found none of the major AI crawlers rendered JavaScript as of 2024-12-17, while Google's Gemini used Googlebot's infrastructure for full JavaScript rendering and ChatGPT and Claude fetched but did not execute JavaScript. Google's dynamic rendering documentation states that dynamic rendering was a workaround and not a long-term solution, and recommends server-side rendering, static rendering, or hydration instead.

## Claims (42)

### Documented position (19)

- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Google processes JavaScript web apps in three main phases.
  - as of: 2026-03-04
  - quote: "Google processes JavaScript web apps in three main phases:"
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Google Search runs JavaScript with an evergreen version of Chromium.
  - as of: 2026-03-04
  - quote: "While Google Search runs JavaScript with an evergreen version of Chromium, there are a few things that you can optimize."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that all pages with a 200 HTTP status code are sent to the rendering queue, no matter whether JavaScript is present on the page.
  - as of: 2026-03-04
  - quote: "All pages with a 200 HTTP status code are sent to the rendering queue, no matter whether JavaScript is present on the page."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Googlebot queues all pages with a 200 HTTP status code for rendering, unless a robots meta tag or header tells Google not to index the page.
  - as of: 2026-03-04
  - quote: "Googlebot queues all pages with a 200 HTTP status code for rendering, unless a robots meta tag or header tells Google not to index the page."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that a page may stay on the rendering queue for a few seconds but can take longer.
  - as of: 2026-03-04
  - quote: "The page may stay on this queue for a few seconds, but it can take longer than that. Once Google's resources allow, a headless Chromium renders the page and executes the JavaScript."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that once Google's resources allow, a headless Chromium renders the page and executes the JavaScript.
  - as of: 2026-03-04
  - quote: "The page may stay on this queue for a few seconds, but it can take longer than that. Once Google's resources allow, a headless Chromium renders the page and executes the JavaScript."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that server-side or pre-rendering is still a great idea.
  - as of: 2026-03-04
  - quote: "Keep in mind that server-side or pre-rendering is still a great idea because it makes your website faster for users and crawlers, and not all bots can run JavaScript."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that server-side or pre-rendering makes your website faster for users and crawlers.
  - as of: 2026-03-04
  - quote: "Keep in mind that server-side or pre-rendering is still a great idea because it makes your website faster for users and crawlers, and not all bots can run JavaScript."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that not all bots can run JavaScript.
  - as of: 2026-03-04
  - quote: "Keep in mind that server-side or pre-rendering is still a great idea because it makes your website faster for users and crawlers, and not all bots can run JavaScript."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Google Search won't render JavaScript from blocked files.
  - as of: 2026-03-04
  - quote: "If it marks the URL as disallowed, then Googlebot skips making an HTTP request to this URL and skips the URL. Google Search won't render JavaScript from blocked files or on blocked pages."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Google Search won't render JavaScript on blocked pages.
  - as of: 2026-03-04
  - quote: "If it marks the URL as disallowed, then Googlebot skips making an HTTP request to this URL and skips the URL. Google Search won't render JavaScript from blocked files or on blocked pages."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that Google's Web Rendering Service may ignore caching headers.
  - as of: 2026-03-04
  - quote: "Googlebot caches aggressively in order to reduce network requests and resource usage. WRS may ignore caching headers. This may lead WRS to use outdated JavaScript or CSS resources."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's JavaScript SEO basics documentation states that ignoring caching headers may lead Google's Web Rendering Service to use outdated JavaScript or CSS resources.
  - as of: 2026-03-04
  - quote: "Googlebot caches aggressively in order to reduce network requests and resource usage. WRS may ignore caching headers. This may lead WRS to use outdated JavaScript or CSS resources."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- **[documented-position]** Google Search Central's dynamic rendering documentation states that dynamic rendering was a workaround.
  - as of: 2025-12-10
  - quote: "Dynamic rendering was a workaround and not a long-term solution for problems with JavaScript-generated content in search engines."
  - quote: "Instead, we recommend that you use server-side rendering, static rendering, or hydration as a solution."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
- **[documented-position]** Google Search Central's dynamic rendering documentation states that dynamic rendering was not a long-term solution.
  - as of: 2025-12-10
  - quote: "Dynamic rendering was a workaround and not a long-term solution for problems with JavaScript-generated content in search engines."
  - quote: "Instead, we recommend that you use server-side rendering, static rendering, or hydration as a solution."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
- **[documented-position]** Google Search Central's dynamic rendering documentation recommends server-side rendering, static rendering, or hydration instead.
  - as of: 2025-12-10
  - quote: "Dynamic rendering was a workaround and not a long-term solution for problems with JavaScript-generated content in search engines."
  - quote: "Instead, we recommend that you use server-side rendering, static rendering, or hydration as a solution."
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
  - source: https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering
- **[documented-position]** JavaScript rendering by AppleBot is performed through a browser-based crawler.
  - as of: 2024-12-17
  - quote: "AppleBot renders JavaScript through a browser-based crawler, similar to Googlebot. It processes JavaScript, CSS, Ajax requests, and other resources needed for full-page rendering."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[documented-position]** The browser-based crawler used for JavaScript rendering by AppleBot is similar to Googlebot.
  - as of: 2024-12-17
  - quote: "AppleBot renders JavaScript through a browser-based crawler, similar to Googlebot. It processes JavaScript, CSS, Ajax requests, and other resources needed for full-page rendering."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[documented-position]** JavaScript rendering by AppleBot processes JavaScript, CSS, Ajax requests and other resources needed for full-page rendering.
  - as of: 2024-12-17
  - quote: "AppleBot renders JavaScript through a browser-based crawler, similar to Googlebot. It processes JavaScript, CSS, Ajax requests, and other resources needed for full-page rendering."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler

### Measured finding (19)

- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports that out of over 100,000 Googlebot fetches analyzed on nextjs.org, excluding status code errors and non-indexable pages, 100% of HTML pages resulted in full-page renders.
  - as of: 2024-07-31
  - quote: "Out of over 100,000 Googlebot fetches analyzed on nextjs.org, excluding status code errors and non-indexable pages, 100% of HTML pages resulted in full-page renders, including pages with complex JS interactions."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** The study described in Vercel's blog post on how Google handles JavaScript used Vercel's infrastructure.
  - as of: 2024-07-31
  - quote: "To investigate the following myths, we conducted a study using Vercel's infrastructure and MERJ's Web Rendering Monitor (WRM) technology. Our research focused on nextjs.org , with supplemental data from monogram.io and basement.io , spanning from April 1 to April 30, 2024."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** The study described in Vercel's blog post on how Google handles JavaScript used MERJ's Web Rendering Monitor technology.
  - as of: 2024-07-31
  - quote: "To investigate the following myths, we conducted a study using Vercel's infrastructure and MERJ's Web Rendering Monitor (WRM) technology. Our research focused on nextjs.org , with supplemental data from monogram.io and basement.io , spanning from April 1 to April 30, 2024."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** The study described in Vercel's blog post on how Google handles JavaScript focused on nextjs.org.
  - as of: 2024-07-31
  - quote: "To investigate the following myths, we conducted a study using Vercel's infrastructure and MERJ's Web Rendering Monitor (WRM) technology. Our research focused on nextjs.org , with supplemental data from monogram.io and basement.io , spanning from April 1 to April 30, 2024."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** The study described in Vercel's blog post on how Google handles JavaScript used supplemental data from monogram.io and basement.io.
  - as of: 2024-07-31
  - quote: "To investigate the following myths, we conducted a study using Vercel's infrastructure and MERJ's Web Rendering Monitor (WRM) technology. Our research focused on nextjs.org , with supplemental data from monogram.io and basement.io , spanning from April 1 to April 30, 2024."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** The study described in Vercel's blog post on how Google handles JavaScript spanned from April 1 to April 30, 2024.
  - as of: 2024-07-31
  - quote: "To investigate the following myths, we conducted a study using Vercel's infrastructure and MERJ's Web Rendering Monitor (WRM) technology. Our research focused on nextjs.org , with supplemental data from monogram.io and basement.io , spanning from April 1 to April 30, 2024."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports a median (50th percentile) rendering delay of 10 seconds.
  - as of: 2024-07-31
  - quote: "Rendering delays: We examined the time difference between Google's initial crawl of a page and its completion of rendering, using data from over 37,000 matched server-beacon pairs on nextjs.org ."
  - quote: "50th percentile (median): 10 seconds."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript measures the rendering delay as the time between Google's initial crawl of a page and its completion of rendering.
  - as of: 2024-07-31
  - quote: "Rendering delays: We examined the time difference between Google's initial crawl of a page and its completion of rendering, using data from over 37,000 matched server-beacon pairs on nextjs.org ."
  - quote: "50th percentile (median): 10 seconds."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript uses data from over 37,000 matched server-beacon pairs on nextjs.org.
  - as of: 2024-07-31
  - quote: "Rendering delays: We examined the time difference between Google's initial crawl of a page and its completion of rendering, using data from over 37,000 matched server-beacon pairs on nextjs.org ."
  - quote: "50th percentile (median): 10 seconds."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports that the 25th percentile of pages were rendered within 4 seconds of the initial crawl.
  - as of: 2024-07-31
  - quote: "Surprisingly, the 25th percentile of pages were rendered within 4 seconds of the initial crawl, challenging the notion of a long "queue.""
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports that pages with noindex meta tags in the initial HTML response were not rendered, regardless of JS content.
  - as of: 2024-07-31
  - quote: "Pages with noindex meta tags in the initial HTML response were not rendered, regardless of JS content. Client-side removal of noindex tags is not effective for SEO purposes; if a page contains the noindex tag in the initial HTML response, it won't be rendered, and the JavaScript that removes the tag won't be executed."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports that client-side removal of noindex tags is not effective for SEO purposes.
  - as of: 2024-07-31
  - quote: "Pages with noindex meta tags in the initial HTML response were not rendered, regardless of JS content. Client-side removal of noindex tags is not effective for SEO purposes; if a page contains the noindex tag in the initial HTML response, it won't be rendered, and the JavaScript that removes the tag won't be executed."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports finding no significant difference in Google's success rate in rendering pages with varying levels of JavaScript complexity.
  - as of: 2024-07-31
  - quote: "We found no significant difference in Google's success rate in rendering pages with varying levels of JS complexity. At nextjs.org 's scale, we also found no correlation between JavaScript complexity and rendering delay. However, more complex JS on a much larger site can impact crawl efficiency ."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on how Google handles JavaScript reports finding no correlation between JavaScript complexity and rendering delay at nextjs.org's scale.
  - as of: 2024-07-31
  - quote: "We found no significant difference in Google's success rate in rendering pages with varying levels of JS complexity. At nextjs.org 's scale, we also found no correlation between JavaScript complexity and rendering delay. However, more complex JS on a much larger site can impact crawl efficiency ."
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[measured-finding]** Vercel's blog post on AI crawlers reports that its analysis found none of the major AI crawlers currently render JavaScript.
  - as of: 2024-12-17
  - quote: "Our analysis shows a clear divide in JavaScript rendering capabilities among AI crawlers. To validate our findings, we analyzed both Next.js applications and traditional web applications using different tech stacks."
  - quote: "The results consistently show that none of the major AI crawlers currently render JavaScript."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[measured-finding]** Vercel's blog post on AI crawlers reports, regarding JavaScript rendering, that ChatGPT crawlers fetch JavaScript files at 11.50% of requests.
  - as of: 2024-12-17
  - quote: "The data indicates that while ChatGPT and Claude crawlers do fetch JavaScript files (ChatGPT: 11.50%, Claude: 23.84% of requests), they don't execute them. They can't read client-side rendered content."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[measured-finding]** Vercel's blog post on AI crawlers reports, regarding JavaScript rendering, that Claude crawlers fetch JavaScript files at 23.84% of requests.
  - as of: 2024-12-17
  - quote: "The data indicates that while ChatGPT and Claude crawlers do fetch JavaScript files (ChatGPT: 11.50%, Claude: 23.84% of requests), they don't execute them. They can't read client-side rendered content."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[measured-finding]** Vercel's blog post on AI crawlers reports, regarding JavaScript rendering, that ChatGPT and Claude crawlers do not execute JavaScript files.
  - as of: 2024-12-17
  - quote: "The data indicates that while ChatGPT and Claude crawlers do fetch JavaScript files (ChatGPT: 11.50%, Claude: 23.84% of requests), they don't execute them. They can't read client-side rendered content."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler
- **[measured-finding]** Vercel's blog post on AI crawlers reports, regarding JavaScript rendering, that ChatGPT and Claude crawlers cannot read client-side rendered content.
  - as of: 2024-12-17
  - quote: "The data indicates that while ChatGPT and Claude crawlers do fetch JavaScript files (ChatGPT: 11.50%, Claude: 23.84% of requests), they don't execute them. They can't read client-side rendered content."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler

### Practical effect (1)

- **[practical-effect]** Vercel's blog post on AI crawlers reports that Google's Gemini leverages Googlebot's infrastructure, enabling full JavaScript rendering.
  - as of: 2024-12-17
  - quote: "Google's Gemini leverages Googlebot's infrastructure, enabling full JavaScript rendering."
  - source: https://vercel.com/blog/the-rise-of-the-ai-crawler

### Echoed without a primary source (3)

- **[echoed-claim]** Vercel's blog post on how Google handles JavaScript lists 'Google can't render client-side JavaScript' as one of a number of old beliefs.
  - as of: 2024-07-31
  - quote: "We've noticed that a number of old beliefs have stuck around and kept the community unsure about best practices for application SEO:"
  - quote: ""Google can't render client-side JavaScript.""
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[echoed-claim]** The old beliefs listed in Vercel's blog post on how Google handles JavaScript have stuck around.
  - as of: 2024-07-31
  - quote: "We've noticed that a number of old beliefs have stuck around and kept the community unsure about best practices for application SEO:"
  - quote: ""Google can't render client-side JavaScript.""
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- **[echoed-claim]** The old beliefs listed in Vercel's blog post on how Google handles JavaScript have kept the community unsure about best practices for application SEO.
  - as of: 2024-07-31
  - quote: "We've noticed that a number of old beliefs have stuck around and kept the community unsure about best practices for application SEO:"
  - quote: ""Google can't render client-side JavaScript.""
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
  - source: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process

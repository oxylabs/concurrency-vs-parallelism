# Concurrency vs. Parallelism

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=Concurrency+vs+Parallelism&color=brightgreen" />](https://github.com/topics/Concurrency-vs-Parallelism)

- [What is concurrency?](#what-is-concurrency)
- [What is a thread?](#what-is-a-thread)
- [Practical example](#practical-example)
- [Using concurrency to speed up processes](#using-concurrency-to-speed-up-processes)
- [What is parallelism?](#what-is-parallelism)
- [Using parallelism to speed up processes](#using-parallelism-to-speed-up-processes)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

This article gives you an overview of the differences between concurrency and parallelism. 

This article gives you an overview of cURL.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/concurrency-vs-parallelism?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877).

## What is concurrency?

Concurrency is pausing and resuming threads.

This capability of modern CPUs to pause and resume tasks so fast gives an illusion that the tasks are running in parallel. **However, this is not parallel. This is concurrent.**

Concurrency can be broadly understood as multi-threading. There are usually many ways of creating concurrent applications, and threading is just one of them. 

### What is a thread?

In broad terms, a thread is the smallest set of tasks that can be handled and managed by the operating system without any dependencies on each other. 

Python provides a powerful threading module for creating and managing threads. 

## Practical example

To understand how concurrency works, let’s solve a practical problem. The task is to process over 200 pages as fast as possible. Here are the details:

**Step 1.** Go to the Wikipedia page with [a list of countries by population](https://en.wikipedia.org/wiki/List_of_countries_by_population_(United_Nations)) and get the links of all the 233 countries listed on this page.

**Step 2.** Go to all these 233 pages and save the HTML locally.

Let’s create a function to get all the links. At first, we won’t involve concurrency or parallelism here.

```python
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin

def get_links():
    countries_list = 'https://en.wikipedia.org/wiki/List_of_countries_by_population_(United_Nations)'
    all_links = []
    response = requests.get(countries_list)
    soup = BeautifulSoup(response.text, "lxml")
    countries_el = soup.select('td .flagicon+ a')
    for link_el in countries_el:
        link = link_el.get("href")
        link = urljoin(countries_list, link)
        all_links.append(link)
    return all_links
```

Create a function to fetch and save a link.

```python
def fetch(link):
    response = requests.get(link)
    with open(link.split("/")[-1]+".html", "wb") as f:
        f.write(response.content)
```

Finally, let’s call this function in a loop:

```python
import time

if __name__ == '__main__':
    links = get_links()
    print(f"Total pages: {len(links)}")
    start_time = time.time()
    # This for loop will be optimized
    for link in links:
        fetch(link)

    duration = time.time() - start_time
    print(f"Downloaded {len(links)} links in {duration} seconds")
```

With our computer, this took **137.37 seconds.** Our objective is to bring this time down.

### Using concurrency to speed up processes

Although we can create threads manually, we’ll have to start them manually and call the join method on each thread so that the main program waits for all these threads to complete.

The better approach is to use the `ThreadPoolExecutor` class. 

First, we need to import ThreadPoolExecutor:

```
from concurrent.futures import ThreadPoolExecutor
```

Now, the for loop written above can be changed to the following.

```
with ThreadPoolExecutor(max_workers=16) as executor:
      executor.map(fetch, links)
```

The final result is astonishing! All these 233 links were downloaded in **11.23 seconds**. 

## What is parallelism?

This is a type of computation in which multiple processors carry out many processes simultaneously. 

Parallelism is multiple threads running on multiple CPUs.

### Using parallelism to speed up processes

Let’s start with importing the required module:

```python
from multiprocessing import Pool, cpu_count
```

Now we can replace the for loop in the synchronous code with this code:

```python
with Pool(cpu_count()) as p:
        p.map(fetch, links)
```

This fetches all 233 links in **18.10 seconds**. It’s also noticeably faster than the synchronous version which took around 138 seconds.

If you wish to learn more about Concurrency vs. Parallelism, see our [blog post](https://oxylabs.io/blog/concurrency-vs-parallelism?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Threads in Python | What a thread is, and what the GIL does and does not prevent |
| A sequential baseline | The same workload run one item at a time, timed |
| Concurrency with threads | Overlapping waiting work, and the speed-up that follows |
| Parallelism with processes | Separate processes using separate cores for CPU-bound work |
| Choosing between them | Which model fits I/O-bound work and which fits CPU-bound work |
| Scraping many URLs | Why fetching pages is the textbook case for concurrency |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What is the difference between concurrency and parallelism?

Concurrency is a structure: several tasks are in progress at once, interleaved on possibly one core. Parallelism is an execution property: several tasks literally run at the same instant on different cores. Concurrent code may or may not run in parallel; parallel code is always concurrent.

### Which one speeds up web scraping?

Concurrency. Fetching pages is dominated by waiting on the network, and threads let one request wait while another is sent. Extra cores do not make a server answer faster.

### When is parallelism the right answer?

When the work is CPU-bound — parsing a large number of documents, image processing, heavy numerical work. Those need real cores, which in Python means processes rather than threads.

### Does the GIL make Python threads useless?

No. The GIL prevents two threads from executing Python bytecode simultaneously, but it is released during I/O. That is exactly when scraping threads are waiting, so they overlap perfectly well.

### How many threads should I use for scraping?

More than one, far fewer than you might guess, and always within what the target can reasonably serve. If you need real volume, let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877) handle concurrency and retries on its own infrastructure instead of scaling threads on yours.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877)
- [Concurrency vs parallelism](https://oxylabs.io/blog/concurrency-vs-parallelism?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877) — the full write-up
- [Python web scraping](https://oxylabs.io/blog/python-web-scraping?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=concurrency-vs-parallelism&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

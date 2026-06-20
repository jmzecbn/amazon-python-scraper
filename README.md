# Python Amazon Scraper 完整教程：用 requests + BeautifulSoup 抓取商品数据，如何绕过反爬虫？遇到 IP 封锁怎么办？（附 ScraperAPI 结构化数据方案对比）

你写好了 Python 代码，发出 GET 请求，然后……拿到了一页亚马逊的验证码页面。

这是 99% 做 **Python Amazon Scraper** 的人都会碰到的第一道坎。亚马逊的反爬系统不是摆设，它会检查你的 IP、User-Agent、请求频率、甚至浏览器指纹。你以为只是加个 header 就能过，结果跑了一百条请求之后，IP 直接被封。

这篇文章会带你把整个过程理清楚——从零搭建 Amazon 爬虫、手动应对反爬机制、再到用 ScraperAPI 的结构化接口把这些麻烦一次性解决掉，帮你找到真正适合自己场景的方案。

---

## 为什么要用 Python 抓取 Amazon 数据？

电商卖家、价格监控工具、竞品分析研究……有太多场景需要大批量的 Amazon 商品数据了。

常见用途包括：

- **价格监控**：追踪竞品 ASIN 的价格波动，动态调整自己的定价策略
- **市场调研**：抓取某类目下的热销商品、评分、评论数量，判断市场趋势
- **库存跟踪**：监控特定商品的库存状态，发现补货时机
- **SEO/关键词研究**：分析搜索结果页的商品标题和描述，找出高频词

Python 因为库生态完善（requests、BeautifulSoup、Selenium、Scrapy……），成为大多数开发者做 Amazon 数据抓取的首选语言。但抓 Amazon 不像抓一般静态网站，它有专门的反爬机制，上手踩坑是必然的。

---

## 从零开始：用 requests + BeautifulSoup 搭建 Amazon 爬虫

### 环境准备

先安装必要的库：

bash
pip install requests beautifulsoup4 fake-useragent


- `requests`：发送 HTTP 请求，拿到页面 HTML
- `beautifulsoup4`：解析 HTML，提取你想要的数据字段
- `fake-useragent`：随机生成 User-Agent，降低被识别的概率

### 发送请求——最容易踩的第一个坑

新手最常写的代码长这样：

python
import requests

url = "https://www.amazon.com/dp/B09G9HD6PD"
response = requests.get(url)
print(response.text)


结果拿到的不是商品页，而是亚马逊的反爬拦截页面，甚至直接返回 503。

问题在哪？亚马逊会检查请求头里的 `User-Agent` 字段。默认的 Python requests 发出的请求头非常明显，一眼就被识别为爬虫。

**解决方法：加上浏览器 Header**

python
import requests

headers = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/124.0.0.0 Safari/537.36"
    ),
    "Accept-Language": "en-US,en;q=0.9",
    "Accept-Encoding": "gzip, deflate, br",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Referer": "https://www.google.com/",
}

url = "https://www.amazon.com/dp/B09G9HD6PD"
response = requests.get(url, headers=headers)
print(response.status_code)


加上 Header 之后，请求成功率会提高不少——但这只是第一关。

### 解析 HTML，提取商品数据

拿到 HTML 之后，用 BeautifulSoup 解析：

python
from bs4 import BeautifulSoup

soup = BeautifulSoup(response.text, "html.parser")

# 商品标题
title = soup.find(id="productTitle")
print(title.get_text(strip=True) if title else "未找到标题")

# 商品价格
price = soup.find("span", {"class": "a-price-whole"})
print(price.get_text(strip=True) if price else "未找到价格")

# 评分
rating = soup.find("span", {"class": "a-icon-alt"})
print(rating.get_text(strip=True) if rating else "未找到评分")

# 评论数量
review_count = soup.find("span", {"id": "acrCustomerReviewText"})
print(review_count.get_text(strip=True) if review_count else "未找到评论数")


这段代码在单个页面上运行通常没问题，但亚马逊的 HTML 结构会因为商品类别、促销状态、地区不同而发生变化。今天能跑的代码，改天可能某个 class 名字变了就直接挂掉。

### 抓取搜索结果页

有时候你不是要抓某个具体商品，而是要抓某个关键词下的所有搜索结果：

python
import requests
from bs4 import BeautifulSoup
import time
import random

headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Accept-Language": "en-US,en;q=0.9",
}

def scrape_amazon_search(keyword, pages=3):
    results = []
    for page in range(1, pages + 1):
        url = f"https://www.amazon.com/s?k={keyword}&page={page}"
        response = requests.get(url, headers=headers)
        soup = BeautifulSoup(response.text, "html.parser")
        
        products = soup.find_all("div", {"data-component-type": "s-search-result"})
        for product in products:
            title_elem = product.find("h2")
            price_elem = product.find("span", {"class": "a-price-whole"})
            
            results.append({
                "title": title_elem.get_text(strip=True) if title_elem else "",
                "price": price_elem.get_text(strip=True) if price_elem else "",
            })
        
        # 模拟人类操作，加随机延迟
        time.sleep(random.uniform(2, 5))
    
    return results


注意那个 `time.sleep(random.uniform(2, 5))`——这很重要。连续高频请求是触发封锁最快的方式之一。

---

## 亚马逊的反爬机制到底有多强？

说实话，亚马逊在反爬这件事上投入了相当大的资源。它的检测系统会分析：

- **IP 声誉**：数据中心的 IP 直接标红，住宅 IP 成功率更高
- **请求频率**：短时间内大量请求，立刻触发封锁
- **浏览器指纹**：即使你模拟了 User-Agent，TLS 指纹、JavaScript 行为依然会暴露你是爬虫
- **行为模式**：真实用户会有随机滚动、点击停顿，纯代码请求的行为太规整

加了 Header 只是最基础的应对。如果你想抓的量稍微大一点——比如同时监控几百个 ASIN——纯手动应对这些问题，成本非常高。

你需要：轮换代理池、处理 CAPTCHA、维护 Session、应对 JavaScript 渲染……每一个都是独立的工程量。

---

## 更省事的方案：用 ScraperAPI 处理所有脏活

这时候就该轮到 ScraperAPI 出场了。

ScraperAPI 是一个专门面向开发者的网页抓取 API，核心思路很简单：**你只管传目标 URL，其他的代理轮换、CAPTCHA 处理、浏览器模拟都交给它**。

对于 Amazon 这种反爬机制强的站点，ScraperAPI 还提供了专门的**结构化数据接口（Structured Data Endpoints）**，直接返回清洗好的 JSON，不用你自己写任何解析代码。

👉 [免费试用 ScraperAPI，获取 5000 次 API 调用额度](https://www.scraperapi.com/?fp_ref=coupons)

### 方法一：通过 ScraperAPI 代理发送请求

最基础的用法——在 URL 前面套上 ScraperAPI 的代理：

python
import requests

API_KEY = "your_api_key_here"
target_url = "https://www.amazon.com/dp/B09G9HD6PD"

payload = {
    "api_key": API_KEY,
    "url": target_url,
    "render": "true"  # 开启 JS 渲染
}

response = requests.get("https://api.scraperapi.com", params=payload)
print(response.text)


就这几行，ScraperAPI 会自动处理代理轮换和 CAPTCHA。

### 方法二：直接用 Amazon 结构化数据接口

更推荐的做法是用它的 Amazon Product 专属接口，直接拿 JSON：

python
import requests

API_KEY = "your_api_key_here"
asin = "B09G9HD6PD"

url = f"https://api.scraperapi.com/structured/amazon/product?api_key={API_KEY}&asin={asin}"
response = requests.get(url)
data = response.json()

print(data["name"])        # 商品名称
print(data["price"])       # 价格
print(data["rating"])      # 评分
print(data["reviews"])     # 评论数


返回的是干净的 JSON，不用写任何 BeautifulSoup 解析逻辑，也不用担心页面结构变化导致代码挂掉。

ScraperAPI 的 Amazon 结构化接口支持抓取：商品详情页、搜索结果页、商品评论、历史优惠信息等，覆盖了大多数电商数据需求。

---

## 手动方案 vs ScraperAPI 对比

| 对比维度 | 手动方案（requests + BS4） | ScraperAPI 方案 |
|------|------|------|
| 上手难度 | 低，几行代码就能跑 | 极低，一个 API 调用搞定 |
| 反爬处理 | 需要自己维护代理池、处理 CAPTCHA | 全自动处理，无需关心 |
| 稳定性 | 页面结构变化就会挂掉 | 结构化接口，数据格式稳定 |
| 规模扩展 | 需要自建基础设施 | 按需扩展，最高支持 5 亿次/月 |
| 代码维护成本 | 高，Amazon 改版就要更新 | 低，API 端维护 |
| 适用场景 | 个人小项目、学习练手 | 生产环境、持续性数据采集 |

---

## ScraperAPI 套餐与价格一览

ScraperAPI 提供从免费试用到企业级的完整套餐体系，注册即可获得 7 天试用期和 5000 次免费 API 调用额度，无需信用卡。

| 套餐名称 | 月付价格 | 年付价格（省10%） | API Credits | 并发线程 | 地理定向 | 购买链接 |
|------|------|------|------|------|------|------|
| **Hobby** | $49/月 | $44.10/月 | 100,000 | 20 | 美国 & 欧盟 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/月 | $134.10/月 | 1,000,000 | 50 | 美国 & 欧盟 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/月 | $269.10/月 | 3,000,000 | 100 | 全球精确到国家 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475/月 | $427.50/月 | 5,000,000 | 200 | 全球精确到国家 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/月 | $877.50/月 | 10,500,000 | 300 | 全球精确到国家 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/月 | $1,777.50/月 | 21,500,000 | 500 | 全球精确到国家 |  [立即试用](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | 定制报价 | 定制报价 | 2200万+ | 500+ | 全球精确到国家 |  [联系销售](https://www.scraperapi.com/?fp_ref=coupons) |

所有套餐都包含以下基础能力：JS 渲染、Premium 代理池、JSON 自动解析、代理自动轮换、自定义 Header、CAPTCHA 处理、自动重试、无限带宽、99.9% 正常运行时间保障。

年付方案可以省下 10%，Business 及以上套餐支持按量付费（PAYG），跑完额度不会直接停服，按固定单价继续计费。

---

## 进阶技巧：Python Amazon Scraper 的几个实用细节

### 1. 随机 User-Agent 轮换

如果你用手动方案，可以用 `fake-useragent` 库随机生成 UA：

python
from fake_useragent import UserAgent

ua = UserAgent()
headers = {"User-Agent": ua.random}


每次请求换一个 UA，降低被识别的概率。

### 2. 加随机延迟

不要用固定的 `time.sleep(2)`，改用随机区间：

python
import time
import random

time.sleep(random.uniform(1.5, 4.0))


固定间隔太规律，很容易被检测到。

### 3. 处理分页

Amazon 搜索结果页通常有多页，抓取时需要处理分页逻辑：

python
for page in range(1, max_pages + 1):
    url = f"https://www.amazon.com/s?k={keyword}&page={page}"
    # 发送请求...


用 ScraperAPI 时，直接传搜索关键词给结构化接口，它会帮你处理分页和数据聚合。

### 4. 数据导出

抓到的数据最终要存起来。CSV 是最通用的格式：

python
import csv

with open("amazon_products.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["title", "price", "rating", "asin"])
    writer.writeheader()
    writer.writerows(products)


如果数据量大，可以考虑直接写入数据库（SQLite、PostgreSQL 都行）。

### 5. 只需要基本数据时，从搜索页抓比从商品详情页抓效率高 20 倍

这个技巧来自实战经验——如果你只要商品名、价格、评分、ASIN 这些基本字段，直接从搜索结果页提取就够了，不需要再进入每个商品的详情页。这样请求数量减少了将近 20 倍，成本和速度都大幅改善。

---

## 合法性问题：抓亚马逊数据违法吗？

这个问题每篇教程都会被问到。

结论是：**抓取亚马逊的公开数据本身是合法的**。美国法院在 2019 年的 hiQ v. LinkedIn 案中确立了公开数据抓取的合法性原则。但这里有几个边界要注意：

- **只抓公开数据**：商品标题、价格、评分、评论——这些都是公开可见的，没问题
- **不要登录后抓取**：抓取用户账号内的私人数据，会违反平台 ToS，存在法律风险
- **遵守 robots.txt 的精神**：虽然 robots.txt 在法律上不强制执行，但尊重平台规则是好的实践
- **不要过度请求影响服务**：频繁的高并发请求可能构成 DoS 攻击

商业性质的数据采集，建议走 API 方案（比如 ScraperAPI），这类服务在合规性和稳定性上都有保障。

---

## 适合哪些人用 ScraperAPI 来做 Amazon 爬虫？

如果你是这几类人，ScraperAPI 基本是开箱即用的最优解：

- **电商从业者**：需要持续监控竞品价格和库存，不想把时间花在维护爬虫上
- **数据分析师**：需要批量拉取商品数据做分析，不擅长处理反爬问题
- **产品经理/研究员**：偶尔需要抓一批数据，不想从零搭环境
- **中大规模项目**：单日请求量超过几万次，手动方案的维护成本已经不划算

如果你只是想学习 Python 爬虫的基础原理，用 requests + BeautifulSoup 手动写是最好的练手方式。但如果目的是生产可用的数据管道，就别在反爬机制上浪费时间了。

👉 [注册 ScraperAPI，免费获取 5000 次 API 调用额度开始测试](https://www.scraperapi.com/?fp_ref=coupons)

---

## 小结

做 Python Amazon Scraper 这件事，核心矛盾就一个：**你想要的数据越多，亚马逊的封锁就越积极**。

手动方案（requests + BeautifulSoup）适合入门学习，也适合小规模的偶发性抓取需求。一旦涉及规模化、持续性的数据采集，代理管理、CAPTCHA 处理、页面结构维护这几块的成本加起来，很快就会超过直接用 API 的费用。

ScraperAPI 的逻辑很直接：把处理反爬的复杂性外包出去，让你专注在数据怎么用，而不是数据怎么抓。尤其是它的 Amazon 结构化数据接口，直接返回 JSON，彻底省掉了解析这一层的麻烦。

从免费试用开始，5000 次额度足够验证你的数据需求是否匹配，再决定要不要升级套餐。

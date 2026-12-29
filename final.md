# Verified Data Leak Findings Extract (`ses_56a2bdb296`)

**Source Report:** `research-ses_56a2bdb296.md`  
**Target Indicators Investigated:** `cpbogart@gmail.com`, `newbury306@icloud.com`, `glenavycapital.com`, `209.17.116.163`, `205.178.189.131`, `205.178.145.76`  
**Initial Profiles (unavailable during crawl):** `https://www.linkedin.com/in/christopher-bogart-b3114411`, `https://x.com/cpbogart`

---

## 1. Confirmed Target Data Leaks Found on the Internet

**Result: `0` confirmed data leaks found in the source report.**

A full line-by-line audit of `research-ses_56a2bdb296.md` shows that **none** of the 81 "Exact Target Indicator Matches" or 66 "Detailed Findings" contain verified evidence of the target indicators appearing inside an actual leaked database, paste, dark-web forum post, or breach dump:

- Although the Correlator Agent's `entity_cluster` summaries (Findings **#2–#13**) state *"Email Exposure Records Confirmed"* and cite occurrences across `codeberg.org`, `gitlab.com`, `github.com`, `raidforumscomicun.onion`, and `3araidforumscomicun.onion`, the underlying URLs listed in those exact findings are **Brave Search onion query pages** (`/ask?q=...`, `/images?q=...`, `/news?q=...`, `/videos?q=...`) rather than pages from those target websites.
- Every verbatim indicator match in the report came from either:
  1. The **search query string / page title** echoed back by Brave Search (`.onion`) or Ahmia (`.onion`),
  2. Brave Search `/go/v1/...` **interstitial redirect warnings** pointing to public IP/WHOIS/BGP lookup services (`ipinfo.io`, `ipaddress.com`, `ipv6.bgp.he.net`, `abuseipdb.com`, `whois.com`, `rapiddns.io`), or
  3. One Telegram bot response (`@terrfinder_bot`) that explicitly returned **`No results found`**.

---

## 2. Unverified External Links Returned by Leak / Breach / Archive Search Queries

The source report recorded the following external search-result links and domain references under breach/leak/archive queries. **None of these destination pages were crawled or verified in the report to confirm whether any target indicator actually appears on them:**

### 2.1 `archive.org` / Wayback Machine Links (Query: `209.17.116.163 whois AND "breach" site:archive.org`)
Source: `Search Engine Results (200)` & `Provenance Edges` (`Brave Search (Onion v3)`):

| Title | Brave Redirect URL in Report |
| --- | --- |
| Wayback Machine `https:// web.archive.org › all …` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNgg2HRvg-n4I4Uv7TQRTB027AIS2LAZdlv5Ldx_Y1CS9niIeFoVromWhNIkfYdnXpGhF5fOHodm3hLR-VHqBRPWHAMUoIeFTp-2_qwAj25CmrF1N42x_fCxUNJWpwDzb_joZbQ7fr02at1KhcMVS0ckFGB5S5B3E79E1lXJL1S_OGxGxY6DZPEcJG75aIwlAe-iWdP5gy_ZO8k9NwUoPBGa9bgmj5YsF7Efc_AORsLgool9ttsu0_bFWSFZiyK8brBg` |
| Archive `https:// ia801807.us.archive.org › 6  ›…` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNiX8kv0SYMj_G3VJmJVlAvPMFGEf4a2VROrVJDUgJjpI260Ujx7-OI2WQabUnxBqx2andWOOCHuLCEJ9e66WQSO9V9o6S74UuR4amCMZQI5tXsJP_YSVPHQ_icIvC2xMAt5h9nJAJ4ROIlAHXH_M8KNsy3VEUruGCUJ-i2fAjlsPrAOmzQEBPAyI7JjgLV8EPp4NnJPCszSZlp5qLjUa1PnWCLSR1ovODm9j5fxS3OfDKDGeCTFcfmKc49KC1E6W5lVudtuDRJlObE9p7WRaP_yN3OdNhUvF8XNSgNfmeCg` |
| Archive `https:// ia800701.us.archive.org › 0  ›…` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNgGIqF0G24sJ8lJlJYbvmxVghXM5im3qdKe7Y2l4IEaWJ0upTeOt3N6wVFQ4FDKi6YgyFyHwVFIFppPOtVvbIkLvcHUrUgk8PS6L_-dE-7ocJFrPCdxd6j4IRjmWUoBQLLoEQZhgUGb_EqidqEriPspM-eaKIUPotGnDf1Rk78lU7mxzxrkmbGP2CqMoAl7dpwBVV4su5yFe0xQ9z7X4lzD5Qcs9ZzmRF6VEC4aWvZkzRWARbeaxLfrsHaZ0KjQxZDZ8Osl73T1QA7Bo8YYSAsPjSis_KPfWtBx0FfWWHjWgs4k-VG2DfKzu7dCIhrcMndAg` |
| Wayback Machine `http:// web.archive.org › web  …` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNAamRUfxzHnsXT-6nNU6Yx8Ez9SlrTyKHZihoUSead0FL5sxxAz6zlggYRnrWQBvtxs0lPkCVcbJ-1A7D0gR77U3RBvIiDeoQKFXuvPd4ztcU-ma_0uZQHwvKnqHRvb_jw375z7x_nLB6aSj5GmSR5Q1CkMcTRlg3TOV7zNd02Z7kTaB7pdfTnLzPC_rbad_8U9hpXiP5O-yvUJdD_kxUvbBHeP1Y8QI` |
| Wayback Machine `https:// web.archive.org › all …` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNg4M06-n53MPtVDu9jadlcWcHUo9itGz6CngzBC8F7lb5no09K89ffmqtmSqEWYkX2N9MBcXz1xnsVViqCmZJixZFe8VbhEeVTRDZa_80EDgOC6dpQ-Q8HUoD764L6FmKW9sEV8hnd6Alu1-D-HXwO4O9kO-dQJECmc7lRdRUG1W5V9lBBck-Rrypnt3ZLX66xowOtPz9QVz9w4UHR5hv5eV2rd2c4fSuIqOVByT6AFmkKxrJwA4` |

### 2.2 `reddit.com` Links (Query: `site:reddit.com "glenavycapital.com" breach OR leak`)
Source: `Search Engine Results (200)` (`Brave Search (Onion v3)`):

| Title | Brave Redirect URL in Report |
| --- | --- |
| Reddit `https:// reddit.com › r/fireuk  › hl dat…` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgHyFqDX4t-TI-XoOSr-jQJBmw4PmxidV0vebyzpYXtwQLbbGLlT9xuMuGqtvqF-h_wg-Jspm2UC-7gjKYaIODfmv0sIIDwroklGd3RH3QFFSdak8XyjXALrhTh-reKIkIW6qHaLZ-X71kDayz_RNGfUaKDEUH0sHPuzF6vhp40YFke4UHwHOTMyG6qSlS1JdDz6gwrZLhA-4UnD6KMN6uXQ6rOj-_v_Rkcg7BCmwhtJQTAicAw` |
| Reddit `https:// reddit.com › r/information_secu…` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgf55lOucWM94ue1WjdpZQC49cBvv1d7csoBApmIIksziKm7ZcCoxkezkdBfnDYxan6i1LofDbqFDddTgM6XdYsr2fiu368U5HXKTsqVUZlRvb7QAf7PAroURn-WqJxL45H-jcUGd5jDPURpty6XrSOjgeToIuT_uoothuZf5ENMJ6BZ0rJXg2--OcEEklJpoqVyOsWmTy1FXqpf4Td4HzKVSbEDAVJjCOucM_o1iSR9Ou9r9rpNUh_htnrZB9Z8rG8uTIA0` |
| Reddit `https:// reddit.com › r/technology  › da…` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgpVunRS5l0zxb-46ybseaIeOyGt1ZVFRhxBjOVp7HFPrw2p5Ek28G1E3LCvptPYeDgmwRZEQD0FAW9fTzs4NsxXgA8ZVa1rOIWq2KLdYa1iVZl7gEJM3jAB7UCcdxLySPSDoDqY2vQLwDQA_Byuab3WlGl8zVdpbeHWxKv8uXzWK8xvXNgv6g-KVRqd-VpEOoK7WxZKPa1e8VkeXA3gosuFKv4OYYXFGBb-S4GSOaagyck9uAQ` |
| Reddit `https:// reddit.com › r/technology  › 1 …` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fg0WzJC2TZLN7YrhyJBFeIYsmwfrZbd0oF4iZlFmMflkfFxdUcQDKNOJiQ4fY9iu5CrIb-vvdeTLG6hw7_h2y7ba1Q9pS-QrcWinXw8hFu953BTuv6hRypJhG-f_SLjjYcZslY9sgQIWPOPZIWCtYKRTT4oxPtciOgrJ5RZkJ6dlrAhhwcGSf0DgkeoH6PFxeBU0BCAa-v0KhCnH3d1zeFLJkNLuEAK9161p9bOElNMY5Dwo` |
| Reddit `https:// reddit.com › r/hackeralerts  › …` | `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fhNcK4hf9uAEkCAvOShJZUbSqWVVoOxt4-V6Fx0u1GiQtjp-HBiFsMafqlstmtPa3S6GFKmR5OyGhiWkVv4eQRKY2tMP2z6eMpFoMeFcgs4XwlpUDopQHfk8s-RN4oaztB87te70zujnJCl_lC0zo5Bd73gYsiZyaa7wLPdibWLjpn34BZ9oMj5Swd35J-x3yBqf94q9t92lPwYXQdPzm7R0ufb-DlPkbbZWO2P_cWwHiX9Ka4LySBw` |

### 2.3 `leak-lookup.com` Search-Result Labels (Provenance Table Only)
Source: `Full Provenance Edges Table` (lines 1134–1137) for query `209.17.116.163 OR 205.178.189.131 OR 205.178.145.76 site:leak-lookup.com`:
- `Leak-lookup https:// status.leak-lookup.co…`
- `Leak Lookup https:// leak-lookup.com › bre…`
- `Leak Lookup https:// leak-lookup.com Leak …`
- `Leak Lookup https:// leak-lookup.com › doc…`

*(No crawled content or target matches from `leak-lookup.com` exist in the report.)*

### 2.4 `databreach.com` URLs Mentioned in Cluster Findings
- `https://databreach.com/breach`
- `https://databreach.com/account/dashboard`

*(Note: Only the site's generic contact address `contact@databreach.com` was extracted from these URLs; no target indicators were recorded on them.)*

---

## 3. Breach / Leak Queries Where Snippets Showed Unrelated Leaks (Target Only in Query String)

In these `Detailed Findings`, Brave Search returned snippets mentioning third-party breaches/forums, while the target indicator appeared **only** in the Brave Search query string / page title:

- **Finding #24** (`https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=%22newbury306%40icloud.com%22+leak+OR+breach+OR+forum`): Returned general BreachForums results; report explicitly notes *"the email address newbury306@icloud.com does not appear in any result snippet; it only appears in the query string itself."*
- **Findings #33, #35, #36** (`205.178.189.131 205.178.145.76 breach leak forum site:archive.org`): Returned unrelated `archive.org` items (Meltdown processor vulnerability, 2013 Crytek breach, Overwatch beta leaks, May 2016 Nulled.io breach, BreachForums); IP matches were only in the search title/query.
- **Findings #38, #39** (`glenavycapital.com leak breach site:archive.org`): Returned unrelated `archive.org` items (2013–2021 breaches: Crytek, Valve leaked screenshots); domain match was only in the search title/query.
- **Findings #46, #47** (`209.17.116.163 breach leak forum site:archive.org OR site:gitlab.com`): Returned unrelated `archive.org` / `gitlab.com` references (NATO/SiegedSec, EA data leak on RaidForums, 2016 Nulled.io breach, North Korean malware on GitLab); IP match was only in the search title/query.

---

## 4. Exact Negative / Empty Results from Leak Databases & Dark-Web Queries

These entries explicitly recorded **no leak results found** or **no match content visible**:

- **Telegram Lookup (`@terrfinder_bot` — DATA BASE TERRORIST):**
  - URL: `https://t.me/terrfinder_bot/318401` (`2026-12-26T16:53:48+00:00`)
  - Request: `cpbogart@gmail.com`
  - Response Excerpt:
    > 🤷‍No results found
    >
    > At your request, no results were found. Either they are not, or all the words in your request are found too often so that they can be checked. Try to change the request.
    >
    > Request: cpbogart@gmail.com
- **Brave Onion Queries Returning `"Not many great matches came back for your search"` (0 results):**
  - `glenavycapital.com site:darkfeedtor.onion OR site:tordoomtor.onion` (Findings #16, #17)
  - `"cpbogart@gmail.com" OR "newbury306@icloud.com" site:github.com OR site:gitlab.c` (Finding #28)
  - `"cpbogart@gmail.com" OR "newbury306@icloud.com" "t.me/"` (Finding #29)
  - `newbury306@icloud.com site:darkfeedtor23.onion` (Finding #41)
  - `cpbogart@gmail.com site:3araidforumscomicun.onion` (Findings #43, #48, #50)
  - `cpbogart@gmail.com site:darkfeedtor23456789.onion` (Finding #44)
  - `cpbogart@gmail.com site:breachdirectory.org` (Finding #54 — no results from `breachdirectory.org`)
  - `glenavycapital.com exposed email site:raidforumscomicun.onion` (Finding #55)
  - `209.17.116.163 breach leak forum site:raidforumscomicun.onion` (Findings #57, #58, #59)
- **Brave Onion `/ask` Queries Showing Search UI Only (No Breach/Leak Results Visible):**
  - `"cpbogart@gmail.com" (leak OR breach OR forum)` (Finding #21)
  - `"newbury306@icloud.com" leak OR breach OR forum` (Finding #26)
  - `"209.17.116.163" OR "205.178.189.131" OR "205.178.145.76" site:archive.org OR fo` (Finding #30)
  - `newbury306@icloud.com site:darkfeedtor23.onion` (Finding #40)
  - `cpbogart@gmail.com site:darkfeedtor23456789.onion` (Finding #45)
  - `cpbogart@gmail.com site:3araidforumscomicun.onion` (Finding #49)
  - `newbury306@icloud.com site:dehashed.com` (Finding #51)
  - `cpbogart@gmail.com site:breachdirectory.org` (Finding #53)
  - `glenavycapital.com exposed email site:raidforumscomicun.onion` (Finding #56)
  - `209.17.116.163 breach leak forum` (Finding #60)
  - Also listed in `Exact Target Indicator Matches (81)` with search UI context only: `site:haveibeenpwned.com` (#11, #29, #47), `site:intelx.io` (#41, #73, #78), `site:darkfeedtor628hh3kjbsqmujswb2xlhuds` (#32), `site:darkfeed.io` (#35, #36), `site:drunkghost.onion` (#25–#28), `site:shadowforcehiddenwiki.onion` (#50, #51).

---

## 5. Excluded Non-Leak Noise Removed from Original Report

The following categories from `research-ses_56a2bdb296.md` were excluded because they are not data leaks:
- **IP / WHOIS / BGP lookup redirect interstitials** (`ipinfo.io`, `ipaddress.com`, `ipv6.bgp.he.net`, `abuseipdb.com/whois/...`, `whois.com/whois/...`, `rapiddns.io/sameip/...` — Findings #1, #15, #18–#20, #22–#23, #25, #27, #42, #52).
- **Unrelated public/footer emails & entities** (`adsales@brave.com`, `bizdev@brave.com`, `press@brave.com`, `api-sales@brave4u7...onion`, `user-support@brave4u7...onion`, `support@storytoys.com`, `iarpoc@newfold.com`, Apple App Store / Google / game support emails).
- **Unrelated onion scan placeholder** (`abcdefghijklmnop.onion` on `github.com/mylamour/onion.scan.result` and Ahmia's `/blacklist`).
- **Generic GitHub/Wikipedia/Telegram pages** (`github.com/topics/database`, `en.wikipedia.org/wiki/Database`, `github.com/brave/brave-search-mcp-server`, `hackerone.com/brave`, `t.me/opensourcemacosapps`, `t.me/tgpaperplane`, etc.).

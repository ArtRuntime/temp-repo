# Data Leak Findings with Exact URLs (`ses_56a2bdb296`)

**Source Report:** `research-ses_56a2bdb296.md`  
**Target Indicators:** `cpbogart@gmail.com`, `newbury306@icloud.com`, `glenavycapital.com`, `209.17.116.163`, `205.178.189.131`, `205.178.145.76`

> **Audit Note:** **0 confirmed target data leaks** were verified inside `research-ses_56a2bdb296.md`. Every leak/breach finding below includes its **exact URL** from the source report along with what was actually observed at that URL (unverified search-result redirect, unrelated third-party breach snippet, or explicit no-results / search-UI-only page).

---

## 1. Unverified External Search-Result URLs Returned for Leak / Breach / Archive Queries

*(These exact redirect URLs appeared in `Search Engine Results (200)` or `Detailed Findings`. None of the destination pages were crawled in the report to confirm whether any target indicator actually appears on them.)*

### 1.1 `archive.org` / Wayback Machine Results
- **Query:** `209.17.116.163 whois AND "breach" site:archive.org`
- **Results & Exact URLs in Report:**
  1. **Title:** `Wayback Machine https:// web.archive.org › all …`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNgg2HRvg-n4I4Uv7TQRTB027AIS2LAZdlv5Ldx_Y1CS9niIeFoVromWhNIkfYdnXpGhF5fOHodm3hLR-VHqBRPWHAMUoIeFTp-2_qwAj25CmrF1N42x_fCxUNJWpwDzb_joZbQ7fr02at1KhcMVS0ckFGB5S5B3E79E1lXJL1S_OGxGxY6DZPEcJG75aIwlAe-iWdP5gy_ZO8k9NwUoPBGa9bgmj5YsF7Efc_AORsLgool9ttsu0_bFWSFZiyK8brBg`
  2. **Title:** `Archive https:// ia801807.us.archive.org › 6  ›…`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNiX8kv0SYMj_G3VJmJVlAvPMFGEf4a2VROrVJDUgJjpI260Ujx7-OI2WQabUnxBqx2andWOOCHuLCEJ9e66WQSO9V9o6S74UuR4amCMZQI5tXsJP_YSVPHQ_icIvC2xMAt5h9nJAJ4ROIlAHXH_M8KNsy3VEUruGCUJ-i2fAjlsPrAOmzQEBPAyI7JjgLV8EPp4NnJPCszSZlp5qLjUa1PnWCLSR1ovODm9j5fxS3OfDKDGeCTFcfmKc49KC1E6W5lVudtuDRJlObE9p7WRaP_yN3OdNhUvF8XNSgNfmeCg`
  3. **Title:** `Archive https:// ia800701.us.archive.org › 0  ›…`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNgGIqF0G24sJ8lJlJYbvmxVghXM5im3qdKe7Y2l4IEaWJ0upTeOt3N6wVFQ4FDKi6YgyFyHwVFIFppPOtVvbIkLvcHUrUgk8PS6L_-dE-7ocJFrPCdxd6j4IRjmWUoBQLLoEQZhgUGb_EqidqEriPspM-eaKIUPotGnDf1Rk78lU7mxzxrkmbGP2CqMoAl7dpwBVV4su5yFe0xQ9z7X4lzD5Qcs9ZzmRF6VEC4aWvZkzRWARbeaxLfrsHaZ0KjQxZDZ8Osl73T1QA7Bo8YYSAsPjSis_KPfWtBx0FfWWHjWgs4k-VG2DfKzu7dCIhrcMndAg`
  4. **Title:** `Wayback Machine http:// web.archive.org › web  …`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNAamRUfxzHnsXT-6nNU6Yx8Ez9SlrTyKHZihoUSead0FL5sxxAz6zlggYRnrWQBvtxs0lPkCVcbJ-1A7D0gR77U3RBvIiDeoQKFXuvPd4ztcU-ma_0uZQHwvKnqHRvb_jw375z7x_nLB6aSj5GmSR5Q1CkMcTRlg3TOV7zNd02Z7kTaB7pdfTnLzPC_rbad_8U9hpXiP5O-yvUJdD_kxUvbBHeP1Y8QI`
  5. **Title:** `Wayback Machine https:// web.archive.org › all …`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/AT8izu_hYG4fazNJkAFZ808ZInK2vLMLeum5TmfNg4M06-n53MPtVDu9jadlcWcHUo9itGz6CngzBC8F7lb5no09K89ffmqtmSqEWYkX2N9MBcXz1xnsVViqCmZJixZFe8VbhEeVTRDZa_80EDgOC6dpQ-Q8HUoD764L6FmKW9sEV8hnd6Alu1-D-HXwO4O9kO-dQJECmc7lRdRUG1W5V9lBBck-Rrypnt3ZLX66xowOtPz9QVz9w4UHR5hv5eV2rd2c4fSuIqOVByT6AFmkKxrJwA4`

### 1.2 `reddit.com` Results
- **Query:** `site:reddit.com "glenavycapital.com" breach OR leak`
- **Results & Exact URLs in Report:**
  1. **Title:** `Reddit https:// reddit.com › r/fireuk  › hl dat…`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgHyFqDX4t-TI-XoOSr-jQJBmw4PmxidV0vebyzpYXtwQLbbGLlT9xuMuGqtvqF-h_wg-Jspm2UC-7gjKYaIODfmv0sIIDwroklGd3RH3QFFSdak8XyjXALrhTh-reKIkIW6qHaLZ-X71kDayz_RNGfUaKDEUH0sHPuzF6vhp40YFke4UHwHOTMyG6qSlS1JdDz6gwrZLhA-4UnD6KMN6uXQ6rOj-_v_Rkcg7BCmwhtJQTAicAw`
  2. **Title:** `Reddit https:// reddit.com › r/information_secu…`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgf55lOucWM94ue1WjdpZQC49cBvv1d7csoBApmIIksziKm7ZcCoxkezkdBfnDYxan6i1LofDbqFDddTgM6XdYsr2fiu368U5HXKTsqVUZlRvb7QAf7PAroURn-WqJxL45H-jcUGd5jDPURpty6XrSOjgeToIuT_uoothuZf5ENMJ6BZ0rJXg2--OcEEklJpoqVyOsWmTy1FXqpf4Td4HzKVSbEDAVJjCOucM_o1iSR9Ou9r9rpNUh_htnrZB9Z8rG8uTIA0`
  3. **Title:** `Reddit https:// reddit.com › r/technology  › da…`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fgpVunRS5l0zxb-46ybseaIeOyGt1ZVFRhxBjOVp7HFPrw2p5Ek28G1E3LCvptPYeDgmwRZEQD0FAW9fTzs4NsxXgA8ZVa1rOIWq2KLdYa1iVZl7gEJM3jAB7UCcdxLySPSDoDqY2vQLwDQA_Byuab3WlGl8zVdpbeHWxKv8uXzWK8xvXNgv6g-KVRqd-VpEOoK7WxZKPa1e8VkeXA3gosuFKv4OYYXFGBb-S4GSOaagyck9uAQ`
  4. **Title:** `Reddit https:// reddit.com › r/technology  › 1 …`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fg0WzJC2TZLN7YrhyJBFeIYsmwfrZbd0oF4iZlFmMflkfFxdUcQDKNOJiQ4fY9iu5CrIb-vvdeTLG6hw7_h2y7ba1Q9pS-QrcWinXw8hFu953BTuv6hRypJhG-f_SLjjYcZslY9sgQIWPOPZIWCtYKRTT4oxPtciOgrJ5RZkJ6dlrAhhwcGSf0DgkeoH6PFxeBU0BCAa-v0KhCnH3d1zeFLJkNLuEAK9161p9bOElNMY5Dwo`
  5. **Title:** `Reddit https:// reddit.com › r/hackeralerts  › …`  
     **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/go/v1/Abix3r6t5niBazNGDAG9-QuFLmdwV-5XHY46X_8fhNcK4hf9uAEkCAvOShJZUbSqWVVoOxt4-V6Fx0u1GiQtjp-HBiFsMafqlstmtPa3S6GFKmR5OyGhiWkVv4eQRKY2tMP2z6eMpFoMeFcgs4XwlpUDopQHfk8s-RN4oaztB87te70zujnJCl_lC0zo5Bd73gYsiZyaa7wLPdibWLjpn34BZ9oMj5Swd35J-x3yBqf94q9t92lPwYXQdPzm7R0ufb-DlPkbbZWO2P_cWwHiX9Ka4LySBw`

### 1.3 `databreach.com` URLs (Extracted `contact@databreach.com` Only; No Target Leak Shown)
- `https://databreach.com/breach`
- `https://databreach.com/account/dashboard`

---

## 2. Detailed Findings Showing Third-Party / Unrelated Breach Snippets (Target Only in Query String)

- **Finding #24** — `Brave Search results for newbury306@icloud.com leak OR breach OR forum`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=%22newbury306%40icloud.com%22+leak+OR+breach+OR+forum`  
  **Observed Result:** Displays general BreachForums data leak results; report notes `newbury306@icloud.com` does not appear in any result snippet (only in the query string).

- **Finding #33** — `Brave Search Results for 205.178.189.131 205.178.145.76 breach leak forum site:archive.org`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=205.178.189.131+205.178.145.76+breach+leak+forum+site%3Aarchive.org`  
  **Observed Result:** Unrelated `archive.org` video snippets (Meltdown vulnerability, 2013 Crytek breach, Overwatch beta leaks); IP addresses matched only in the search title/query.

- **Finding #35** — `Brave Search Results for 205.178.189.131 205.178.145.76 breach leak forum site:archive.org`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=205.178.189.131+205.178.145.76+breach+leak+forum+site%3Aarchive.org`  
  **Observed Result:** Unrelated `archive.org` news snippets (May 14–16, 2016 Nulled.io breach, BreachForums); IP addresses matched only in the search title/query.

- **Finding #36** — `Search Results for 205.178.189.131 205.178.145.76 breach leak forum site:archive.org`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=205.178.189.131+205.178.145.76+breach+leak+forum+site%3Aarchive.org`  
  **Observed Result:** Search results page for the query; IP addresses matched only in the search title/query.

- **Finding #38** — `glenavycapital.com leak breach site:archive.org - Brave Search`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=glenavycapital.com+leak+breach+site%3Aarchive.org`  
  **Observed Result:** Unrelated `archive.org` snippets (2013–2021 Crytek breach, Valve leaked screenshots); `glenavycapital.com` matched only in the search title/query.

- **Finding #39** — `glenavycapital.com leak breach site:archive.org - Ask Brave`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=glenavycapital.com+leak+breach+site%3Aarchive.org`  
  **Observed Result:** Search query page for `glenavycapital.com leak breach site:archive.org`; domain matched only in the search title/query.

- **Finding #46** — `Search Results for 209.17.116.163 breach leak forum site:archive.org OR site:gitlab.com`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=209.17.116.163+breach+leak+forum+site%3Aarchive.org+OR+site%3Agitlab.com`  
  **Observed Result:** Unrelated `archive.org` / `gitlab.com` snippets (NATO/SiegedSec breach, EA data leak from RaidForums, 2016 Nulled.io breaches); IP matched only in the search title/query.

- **Finding #47** — `209.17.116.163 breach leak forum site:archive.org OR site:gitlab.com - Brave Search`  
  **Exact URL:** `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=209.17.116.163+breach+leak+forum+site%3Aarchive.org+OR+site%3Agitlab.com`  
  **Observed Result:** Unrelated snippets (Nulled.io hacked forum, North Korean malware on GitLab.com); IP matched only in the search title/query.

---

## 3. Exact Findings & Matches with Negative / No-Results / Search-UI-Only Output

### 3.1 Telegram Leak Bot Lookup (`No results found`)
- **Indicator:** `cpbogart@gmail.com` — **DATA BASE TERRORIST (`@terrfinder_bot`)**  
  **Exact URL:** `https://t.me/terrfinder_bot/318401`  
  **Observed Result:** `🤷‍No results found — At your request, no results were found... Request: cpbogart@gmail.com`

### 3.2 Detailed Findings Returning `"Not many great matches"` or Empty Search UI
- **Finding #16** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=glenavycapital.com+site%3Adarkfeedtor.onion+OR+site%3Atordoomtor.onion` (`Not many great matches came back for your search`)
- **Finding #17** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=glenavycapital.com+site%3Adarkfeedtor.onion+OR+site%3Atordoomtor.onion` (`Not many great matches came back for your search`)
- **Finding #21** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=%22cpbogart%40gmail.com%22+%28leak+OR+breach+OR+forum%29` (Search interface only; no leaks or forum posts present)
- **Finding #26** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=%22newbury306%40icloud.com%22+leak+OR+breach+OR+forum` (Search interface only; no results visible)
- **Finding #28** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=%22cpbogart%40gmail.com%22+OR+%22newbury306%40icloud.com%22+site%3Agithub.com+OR+site%3Agitlab.c` (`Not many great matches came back for your search`)
- **Finding #29** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=%22cpbogart%40gmail.com%22+OR+%22newbury306%40icloud.com%22+%22t.me%2F%22` (`Not many great matches`)
- **Finding #30** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=%22209.17.116.163%22+OR+%22205.178.189.131%22+OR+%22205.178.145.76%22+site%3Aarchive.org+OR+fo` (Search interface only; no results visible)
- **Finding #31** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=%22cpbogart%40gmail.com%22+OR+%22newbury306%40icloud.com%22+%22t.me%2F%22` (Search interface only; no results visible)
- **Finding #32** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=%22cpbogart%40gmail.com%22+OR+%22newbury306%40icloud.com%22+site%3Agithub.com+OR+site%3Agitlab.c` (Search interface only; no results present)
- **Finding #34** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/maps/search?q=205.178.189.131+205.178.145.76+breach+leak+forum+site%3Aarchive.org` (Query echo only)
- **Finding #37** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/maps/search?q=glenavycapital.com+leak+breach+site%3Aarchive.org` (7 words; query echo only)
- **Finding #40** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=newbury306%40icloud.com+site%3Adarkfeedtor23.onion` (Search interface only; no `darkfeedtor23.onion` results visible)
- **Finding #41** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=newbury306%40icloud.com+site%3Adarkfeedtor23.onion` (`Not many great matches came back for your search`)
- **Finding #43** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=cpbogart%40gmail.com+site%3A3araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #44** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=cpbogart%40gmail.com+site%3Adarkfeedtor23456789.onion` (`Not many great matches came back for your search`)
- **Finding #45** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=cpbogart%40gmail.com+site%3Adarkfeedtor23456789.onion` (Search interface only; no results)
- **Finding #48** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=cpbogart%40gmail.com+site%3A3araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #49** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=cpbogart%40gmail.com+site%3A3araidforumscomicun.onion` (Search interface only; no results visible)
- **Finding #50** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=cpbogart%40gmail.com+site%3A3araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #51** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=newbury306%40icloud.com+site%3Adehashed.com` (Search interface only; no `dehashed.com` results visible)
- **Finding #53** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=cpbogart%40gmail.com+site%3Abreachdirectory.org` (Search interface only; no `breachdirectory.org` results visible)
- **Finding #54** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=cpbogart%40gmail.com+site%3Abreachdirectory.org` (Query echo only; no `breachdirectory.org` results visible)
- **Finding #55** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=glenavycapital.com+exposed+email+site%3Araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #56** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=glenavycapital.com+exposed+email+site%3Araidforumscomicun.onion` (Search interface only; no `raidforumscomicun.onion` content displayed)
- **Finding #57** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=209.17.116.163+breach+leak+forum+site%3Araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #58** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=209.17.116.163+breach+leak+forum+site%3Araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #59** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=209.17.116.163+breach+leak+forum+site%3Araidforumscomicun.onion` (`Not many great matches came back for your search`)
- **Finding #60** — `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=209.17.116.163+breach+leak+forum` (Search interface only; no substantive breach/leak content)

### 3.3 Additional Leak-Site Queries in `Exact Target Indicator Matches (81)` (Search UI Only)
- **Match #6–#10** (`cpbogart@gmail.com` on `raidforumscomicun.onion`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=cpbogart%40gmail.com+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=cpbogart%40gmail.com+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/news?q=cpbogart%40gmail.com+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=cpbogart%40gmail.com+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/goggles?q=cpbogart%40gmail.com+site%3Araidforumscomicun.onion`
- **Match #11, #29** (`cpbogart@gmail.com` + `newbury306@icloud.com` on `haveibeenpwned.com`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=cpbogart%40gmail.com+newbury306%40icloud.com+site%3Ahaveibeenpwned.com`
- **Match #14, #34** (`cpbogart@gmail.com` / `newbury306@icloud.com` on `archive.org`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=site%3Aarchive.org+%22cpbogart%40gmail.com%22+OR+%22newbury306%40icloud.com%22`
- **Match #30–#32** (`newbury306@icloud.com` on `raidforumscomicun.onion` / `darkfeedtor628hh3kjbsqmujswb2xlhuds`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=newbury306%40icloud.com+breach+leak+forum+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=newbury306%40icloud.com+breach+leak+forum+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=newbury306%40icloud.com+breach+leak+forum+site%3Adarkfeedtor628hh3kjbsqmujswb2xlhuds`
- **Match #41, #73, #78** (`glenavycapital.com`, `205.178.189.131`, `205.178.145.76` on `intelx.io`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=glenavycapital.com+205.178.189.131+205.178.145.76+site%3Aintelx.io`
- **Match #43–#45, #47–#51** (`glenavycapital.com` on `raidforumscomicun.onion`, `haveibeenpwned.com`, `darkfeedtor23.onion`, `shadowforcehiddenwiki.onion`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=glenavycapital.com+exposed+email+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/videos?q=glenavycapital.com+exposed+email+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/maps/search?q=glenavycapital.com+exposed+email+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=glenavycapital.com+site%3Ahaveibeenpwned.com`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=site%3Araidforumscomicun.onion+cpboart%40gmail.com+OR+glenavycapital.com+OR+209.17.1`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=site%3Araidforumscomicun.onion+cpboart%40gmail.com+OR+glenavycapital.com+OR+209.17.1`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=glenavycapital.com+site%3Adarkfeedtor23.onion+OR+site%3Ashadowforcehiddenwiki.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=glenavycapital.com+site%3Adarkfeedtor23.onion+OR+site%3Ashadowforcehiddenwiki.onion`
- **Match #61, #62, #65, #66, #68, #69, #75, #79** (`209.17.116.163` / `205.178.189.131` / `205.178.145.76` on `raidforumscomicun.onion` / `archive.org` / `gitlab.com`):
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=209.17.116.163+breach+leak+forum+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=209.17.116.163+breach+leak+forum+site%3Araidforumscomicun.onion`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=site%3Araidforumscomicun.onion+209.17.116.163+breach+leak`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/images?q=site%3Araidforumscomicun.onion+209.17.116.163+breach+leak`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=site%3Aarchive.org+raidforumscomicun.onion+OR+209.17.116.163`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=209.17.116.163+breach+leak+forum+site%3Aarchive.org+OR+site%3Agitlab.com`
  - `https://search.brave4u7jddbv7cyviptqjc7jusxh72uik7zt6adtckl5f4nwy2v72qd.onion/ask?q=205.178.189.131+205.178.145.76+site%3Aarchive.org`

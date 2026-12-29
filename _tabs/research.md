---
title: Research
---
## Zero-trust democracy

How do public institutions decide who can be trusted online? My postdoctoral research examines how police and border agencies use identity checks, activity logs and continuous monitoring, and what oversight bodies can learn from those records.

## The border as a platform

My doctoral research traced 25 years of collaboration among Australia, Canada, New Zealand, the United Kingdom and the United States. I analysed policy documents, legislation and reviews of seven border apps to understand how governments share information and how travellers contest decisions.

{% assign groups = "Journal articles|Book chapters|Policy papers|Commentary" | split: "|" %}
{% for group in groups %}
## {{ group }}
{: #{{ group | slugify }} }

{% assign works = site.posts | where: "publication", group %}{% for work in works %}- {{ work.byline }} ({{ work.date | date: "%Y" }}). [{{ work.title }}]({{ work.url }}). *{{ work.venue }}*{% if work.details %}, {{ work.details }}{% endif %}.
{% endfor %}
{% endfor %}

## In the news
- Contributed files to: Moore, O. & Sun, Y. (2023). "Assaults are up on TTC, but rising ridership reduces risk," The Globe and Mail. [https://www.theglobeandmail.com/canada/article-ttc-violence-rates/](https://www.theglobeandmail.com/canada/article-ttc-violence-rates/)
- Featured in: Barreto, D. (2023). "Access denied - Tech at the border," Rights back at you (podcast), Amnesty International Canada. [https://amnesty.ca/podcast-access-denied-tech-at-the-border/](https://amnesty.ca/podcast-access-denied-tech-at-the-border/)
- Quoted in: Thorpe, Ryan (2021). “Disquieting trend: The Winnipeg Police Service’s public information office is larger than ever, but it’s providing less information, raising safety concerns and questions about transparency,” The Winnipeg Free Press. [https://www.winnipegfreepress.com/local/silent-terror-disquiet-on-the-warning-front-575386942.html](https://www.winnipegfreepress.com/local/silent-terror-disquiet-on-the-warning-front-575386942.html)

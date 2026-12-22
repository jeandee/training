---
title: Portfolio
---

# Portfolio

The portfolio is in date order, oldest first, so you can follow how my practice developed from February to December 2026. Each stage is tagged with the checklist cluster it covers, so you can also jump straight to a cluster.

{% assign stages = site.pages | where_exp: "p", "p.start" | sort: "start" %}
<div class="table-wrap">
<table>
<caption>Portfolio stages in date order</caption>
<thead>
<tr><th scope="col">When</th><th scope="col">Stage</th><th scope="col">Units</th><th scope="col">Checklist cluster</th></tr>
</thead>
<tbody>
{% for s in stages %}
<tr>
<td>{{ s.period }}</td>
<th scope="row"><a href="{{ s.url | relative_url }}">{{ s.title }}</a></th>
<td>{{ s.units }}</td>
<td>{{ s.cluster | default: "Unit evidence" }}</td>
</tr>
{% endfor %}
</tbody>
</table>
</div>

## Also in this portfolio

- [My teaching philosophy](./philosophy), written as part of Cluster 1.
- [My goals](./goals)
- [About me](./about) and my [CV](./cv)

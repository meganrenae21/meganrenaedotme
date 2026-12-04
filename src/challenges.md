---
title: Challenges
alias: challenges
permalink: /challenges.html
layout: page.njk
---

{% set challenges = collections.challengeHeaders %}

<ul class="todo-list">
    {% for challenge in challenges %}
    <li class="{{ challenge.data.status }}"> <i class="{{ challenge.data.icon }}"></i> <a href="{{ challenge.url }}">{{ challenge.data.title }}</a></li>
    {% endfor %}
</ul>
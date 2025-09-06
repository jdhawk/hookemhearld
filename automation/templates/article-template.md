---
title: "{{ ARTICLE_TITLE }}"
date: {{ PUBLISH_DATE }}T{{ PUBLISH_TIME }}:00-06:00
draft: false
description: "{{ ARTICLE_DESCRIPTION }}"
author: "{{ AUTHOR | default: 'Hookem Herald Staff' }}"
categories: [{{ CATEGORIES }}]
tags: [{{ TAGS }}]
teams: [{{ TEAMS }}]
original_source: "{{ ORIGINAL_SOURCE }}"
original_url: "{{ ORIGINAL_URL }}"
espn_game_id: "{{ ESPN_GAME_ID }}"
game_date: "{{ GAME_DATE }}"
---

{{ ARTICLE_CONTENT }}

<!-- Auto-generated parody article by Hookem Herald automation -->
<!-- Original source: {{ ORIGINAL_SOURCE }} -->
<!-- Generated on: {{ GENERATION_TIMESTAMP }} -->
---
title: "Working with Tally"
date: 2024-09-10T09:00:00+03:00
lastmod: 2026-11-28T09:00:00+03:00
status: complete
category: product
image: "/images/projects/tally.png"
---

## Overview

Tally (tally.xyz) was a New York company whose app DAOs used to run proposals and votes. More than 500 DAOs, including Uniswap and Arbitrum, governed through it. From September 2023 to August 2024 I was a blockchain developer intern there, leading a team of four interns and reporting to the CTO.

*Note: Tally [announced](https://newsletter.tally.xyz/p/tally-is-shutting-down) in March 2026 that it was shutting down. ScopeLift now runs its governance app under the name Cactus. This page covers my work before that.*

## Demo

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin: 24px 0;">
  <iframe src="https://www.loom.com/embed/d22778d6b0c244c3a449dec6ce25430f" title="Working with Tally demo" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe>
</div>

## The problem

A DAO only works if members vote. Proposals were posted on Tally, but members spent their time in email and on DAO forums like Discourse. The notifications were meant to bring each new proposal to where members already were.

## What I did

- **Notifications API:** Led four interns building a GraphQL API that sends new proposals to members by email and posts them to the DAO's Discourse forum, including what happens when a delivery fails.
- **Front end:** Connected the data models to the React interface.
- **Using the product:** Voted on DAO proposals myself to see what members see.

## Outcome

Voting on proposals rose 40% after the notifications launched. The lesson that stayed with me was about incentives more than code: smaller DAOs, where each member had more at stake, voted more than large ones.

## Stack

GraphQL and Apollo, React and Chakra UI, with a JWT-based login we built ourselves.

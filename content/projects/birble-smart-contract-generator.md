---
title: "Birble Contract Generator"
date: 2024-01-22T09:00:00+03:00
lastmod: 2026-11-28T09:00:00+03:00
status: complete
category: web3
image: "/images/projects/birble.png"
---

## Overview

Birble AI turns a plain-language request, such as a token, a vault or a voting contract, into Solidity code a person can read before deploying it. I worked on it in 2024 as a blockchain developer intern.

## The problem

Writing a smart contract by hand takes Solidity, and mistakes are permanent: once a contract is on the blockchain it can't be patched, and money held in it can be lost. An AI that writes contracts is only useful if its output stays within patterns already known to be safe.

## What I built

- **Generation flow:** Worked on the step that turns a user's request into a contract.
- **Guardrails:** Limited output to known-good patterns with conservative defaults, so the generator fills in known templates instead of inventing new logic.
- **Review dashboard:** Built and deployed the dashboard where users read the generated contract before deploying it.
- **Governor contract:** Finished the template for the governance (voting) contract.
- **Planning:** Mapped edge cases in Miro and Figma before writing code.

## Outcome

The generator and the review dashboard were working when my internship ended in 2024. I don't have usage numbers to report.

## Stack

Solidity for the smart contracts, PlanetScale, Vercel, GitHub, Figma, and Miro.

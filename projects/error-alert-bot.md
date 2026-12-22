# Error Alert Bot

> The error monitoring I built for Aroma Care: it watches the server and tells the team what broke and where to look.

From the portfolio of Obada Altarazi. Page: https://obadatarazi.github.io/projects/error-alert-bot

- Company: CupCoding
- Year: 2026
- Role of Obada Altarazi: Designer and developer
- Part of: Aroma Care

## The need

Errors on a live shop sit in log files that nobody reads until a customer complains.

## What was built

- **Grouping:** Errors that differ only by numbers are recognised as the same problem and counted together.
- **No flooding:** Each problem sends one message in a set period, however often it repeats.
- **AI analysis:** Each alert carries a likely cause, the files to check, a suggested fix and a severity, with a daily summary.
- **Privacy:** The address of the failing request is recorded without its query string, which can hold a phone number or a token.

The message arrives with an explanation, so debugging starts at the right file.

## Built with

PHP, Laravel, Queues, Telegram Bot, AI analysis.

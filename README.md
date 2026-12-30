# WhatsApp AI Prompts

**45 ready-to-use prompts to manage WhatsApp with AI assistants** (Claude, ChatGPT, Gemini, Perplexity, Copilot, Grok, Cursor and any MCP client): catch up on chats, summarize groups, read voice notes, draft replies, follow up with clients and send files, with you approving every message.

The prompts work with any WhatsApp MCP server that exposes tools to list chats, read history and send messages. They were written and tested with **[Wapliss](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-ai-prompts)** (`https://wapliss.com/mcp/v1`), a hosted WhatsApp MCP server with a free plan. Tool names below are Wapliss's; other servers use similar ones.

> **Golden rule:** let the AI *read and draft*, and keep *sending* in your hands. Ask it to show you the recipient and the text before it sends anything.

## Contents

- [Setup in 2 minutes](#setup-in-2-minutes)
- [1. Catch up](#1-catch-up)
- [2. Groups](#2-groups)
- [3. Voice notes, photos and documents](#3-voice-notes-photos-and-documents)
- [4. Replies and follow-ups](#4-replies-and-follow-ups)
- [5. Small business and freelancers](#5-small-business-and-freelancers)
- [6. Sending files, locations and polls](#6-sending-files-locations-and-polls)
- [7. Research + WhatsApp](#7-research--whatsapp)
- [8. Daily routines](#8-daily-routines)
- [Tips for better results](#tips-for-better-results)
- [What not to do](#what-not-to-do)

## Setup in 2 minutes

1. Create a free account at [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-ai-prompts) and link WhatsApp with the QR code (**WhatsApp → Settings → Linked devices → Link a device**).
2. Add the MCP server `https://wapliss.com/mcp/v1` to your assistant and approve access. Step-by-step per assistant: [wapliss/wapliss](https://github.com/wapliss/wapliss#connect-your-assistant).
3. Copy any prompt below. Replace the names in *italics* with yours.

---

## 1. Catch up

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 1 | "Show me my latest WhatsApp messages and group them by person." | `get_last_incoming_messages` |
| 2 | "Who wrote to me today that I haven't answered yet? Sort by urgency." | `get_last_incoming_messages`, `get_last_outgoing_messages` |
| 3 | "Summarize everything I received since *yesterday at 6 pm* in 10 bullet points. Mark anything that needs an answer." | `get_last_incoming_messages` |
| 4 | "I was offline for 3 days. Give me a briefing: what's urgent, what's informative, what can wait." | `get_chats`, `get_chat_history` |
| 5 | "Did anyone send me an address, a date or a phone number today? List them with who sent each one." | `get_last_incoming_messages` |
| 6 | "Find the chat with *Martin* and tell me the last thing we agreed on." | `get_chats`, `get_chat_history` |

## 2. Groups

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 7 | "Summarize what was said today in *the family group*. Who asked me something directly?" | `get_chats`, `get_chat_history` |
| 8 | "In *the school parents group*, extract every date, deadline and thing to bring this week." | `get_chat_history` |
| 9 | "Read the last 100 messages in *the team group* and list the decisions, the open questions and who owns each task." | `get_chat_history` |
| 10 | "Who are the admins of *the neighborhood group*, and how many participants does it have?" | `get_group` |
| 11 | "What's the general mood in *the project group* this week? Is anyone frustrated or blocked?" | `get_chat_history` |
| 12 | "Make a 5-line digest of all my groups with activity today, one line per group." | `get_chats`, `get_chat_history` |

## 3. Voice notes, photos and documents

Wapliss transcribes incoming voice notes and describes photos automatically, so the assistant can "listen" and "see" them. Documents arrive with their text page by page (10 full files per week on the free plan, included on Pro).

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 13 | "*Pedro* sent me a long voice note. What is he asking for, in 3 lines?" | `get_chat_history`, `get_message` |
| 14 | "Transcribe the voice notes I got today and tell me which ones need an answer." | `get_last_incoming_messages` |
| 15 | "What's in the photo *Ana* sent me? If there's text (a receipt, a sign, a menu), copy it." | `get_message` |
| 16 | "Read the PDF *the accountant* sent me this week and list the amounts and due dates." | `get_message` |
| 17 | "*The supplier* sent a price list as an image. Turn it into a table with product and price." | `get_message` |

## 4. Replies and follow-ups

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 18 | "Read my chat with *Laura* and draft a friendly reply. Show it to me first; don't send it yet." | `get_chat_history` |
| 19 | "Draft short replies for everyone waiting for an answer today. I'll approve them one by one." | `get_last_incoming_messages`, `send_text_message` |
| 20 | "Reply to *Carlos*: 'Yes, Thursday at 10 works. See you then.' Confirm before sending." | `reply_message` or `send_text_message` |
| 21 | "Which conversations did I leave hanging this week (they wrote last and I never replied)?" | `get_chats`, `get_chat_history` |
| 22 | "Write a polite follow-up for *the client who asked for a quote on Monday* and hasn't replied." | `get_chat_history` |
| 23 | "I need to say no to *Diego's* invitation. Draft a kind message that doesn't close the door." | `get_chat_history` |
| 24 | "Translate *Yuki's* last messages to English and draft my answer in Japanese." | `get_chat_history` |

## 5. Small business and freelancers

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 25 | "List every customer who asked about prices this week, with the product they asked about." | `get_chats`, `get_chat_history` |
| 26 | "Which customers asked for something I promised to send and I didn't send yet?" | `get_chat_history`, `get_last_outgoing_messages` |
| 27 | "Turn today's orders from WhatsApp into a table: customer, product, quantity, delivery address." | `get_last_incoming_messages` |
| 28 | "Find the conversations where someone complained. Summarize each issue and suggest a reply." | `get_chats`, `get_chat_history` |
| 29 | "Draft appointment reminders for the people I booked tomorrow (from my chats). Don't send yet." | `get_chat_history` |
| 30 | "What are the 5 most frequent questions customers asked me this month? Draft an FAQ answer for each." | `get_chat_history` |
| 31 | "*Real estate:* which leads asked to visit a property? List name, property and preferred day." | `get_chats`, `get_chat_history` |
| 32 | "*Clinic:* list patients who asked to reschedule, with the date they proposed." | `get_chat_history` |

## 6. Sending files, locations and polls

| # | Prompt | Tools it uses |
| --- | --- | --- |
| 33 | "Send this PDF to *Laura*: https://example.com/quote.pdf with the caption 'Quote as promised'." | `send_document` |
| 34 | "Send the image https://example.com/menu.jpg to *the team group*." | `send_image` |
| 35 | "Share the location of *Café Tortoni, Buenos Aires* with *Martina*." | `send_location` |
| 36 | "Send *Ana*'s contact card to *Pablo*." | `send_contact` |
| 37 | "Create a poll in *the team group*: 'Next meeting?' with options Friday, Monday, Tuesday." | `send_poll` |
| 38 | "Forward the last message from *the supplier* to *my partner*." | `forward_messages` |

## 7. Research + WhatsApp

Assistants with web search can combine both:

| # | Prompt |
| --- | --- |
| 39 | "Find the opening hours of *the museum* and send them to *the family group*." |
| 40 | "Someone in *the group* asked for a pizza place nearby. Find 3 good options and draft a message with them." |
| 41 | "*Ana* asked me about the visa requirements for Spain. Look them up and draft a short answer with the official link." |

## 8. Daily routines

| # | Prompt |
| --- | --- |
| 42 | **Morning brief:** "Every morning: summarize what came in overnight, what needs an answer today and any dates or deadlines mentioned." |
| 43 | **End of day:** "Close my day: who's waiting for me, what did I promise, and what should I follow up tomorrow?" |
| 44 | **Weekly review:** "Summarize my week on WhatsApp: top conversations, decisions, pending promises, new contacts." |
| 45 | **Check the connection:** "Check my Wapliss account: is WhatsApp connected and how much of today's quota did I use?" (`get_account_status`) |

## Tips for better results

- **Name chats as they appear in WhatsApp** ("Mom", "Team Marketing"), or use the number with country code (`+44 7700 900123`).
- **Say how far back to read:** "last 50 messages", "since Monday". It's faster and more accurate.
- **Ask for drafts first** ("show me before sending"). Good assistants do it anyway because send tools are marked as destructive.
- **Use structure:** ask for tables, bullet points or "max 5 lines".
- **Free plan note (Wapliss):** the AI reads 3 chats that you choose, the last 30 days, 200 times per day, and opens 10 full files per week. Pro unlocks all chats, full history and files.

## What not to do

- ❌ Bulk or unsolicited messages ("send this to all my contacts"). It breaks WhatsApp's rules and can get your number banned; Wapliss blocks it.
- ❌ Reading other people's accounts. Connect only your own number.
- ❌ Sending sensitive data (passwords, card numbers) through the assistant.

## Contributing

Have a prompt that saves you time? Open a pull request adding it to the right section, with the tools it uses. Keep it generic (no real names or numbers).

## Related

- [wapliss/wapliss](https://github.com/wapliss/wapliss): hosted WhatsApp MCP server, setup for every assistant
- [wapliss/wapliss-api-examples](https://github.com/wapliss/wapliss-api-examples): REST API and webhooks for automations
- [wapliss/whatsapp-mcp-guide](https://github.com/wapliss/whatsapp-mcp-guide): how to connect WhatsApp to AI assistants with MCP

---

License: CC BY 4.0. Wapliss is a product of NetDigitalTech LLC. WhatsApp is a trademark of WhatsApp LLC; this project is not affiliated with WhatsApp or Meta.

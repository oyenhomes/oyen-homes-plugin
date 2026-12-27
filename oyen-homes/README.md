# Oyen Homes

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-oyenhomes-oyen-homes-plugin-d65aa75e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-oyenhomes-oyen-homes-plugin-d65aa75e)

List homes for sale or rent on [Oyen Homes](https://oyenhomes.com) and answer buyers from Claude and other AI assistants. Or look for a home: search, compare, save, set an alert, and contact the seller.

## What you need

A free Oyen Homes account with a verified email. You can create one while connecting. Listing a home also needs the free seller workspace, which you can add on the same page.

## Connect

In Claude Code, install the plugin:

```text
/plugin marketplace add oyenhomes/oyen-homes-plugin
/plugin install oyen-homes@oyen-homes-marketplace
```

Then type `/mcp`, choose `oyen-homes` and sign in on the Oyen Homes page. To connect without the plugin:

```text
claude mcp add --transport http oyen-homes https://mcp.oyenhomes.com/mcp
```

## Try it

- "Here are my notes on two apartments. Create a draft for each on Oyen Homes and tell me what's missing."
- "Give me a link to add photos to the first draft from my phone."
- "Change the price of my Example Street home to USD 415,000."
- "Any new enquiries on Oyen Homes? Summarize them and draft a reply to each."
- "Look for a 3-bedroom home to rent in Austin. If there is nothing yet, email me when one is listed."
- "Ask the seller if I can see it on Saturday morning. Show me the message first."
- "Which Oyen Homes plan am I on, and what do the others include?"

## What it can do in your name

| | |
| --- | --- |
| Read | Homes on the public website, your saved homes, alerts and the enquiries you sent, your plan, your listings and drafts, how many people saved or asked about a home, and your buyer enquiries, including the name, email address, phone number and messages of the people who wrote |
| Create and change | Your saved homes and new-home alerts. Private listing drafts, with photos from web links you give. It can also make a link for adding photos from your phone. Anyone who has that link can add photos to that draft and see its title, for up to 24 hours |
| Publish | Submit a draft as a listing. A complete listing can go live on the public website at once |
| Change a published listing | Replace its text, photos or place, once you submit the changes. Change the asking price, which shows to the public at once. Mark a home sold or rented, or take it down, which removes it from the public website at once and cannot be undone here |
| Send | Send a seller the question or viewing request you approve, with your name and email address. Email your reply to the person who made an enquiry. It is sent at once and cannot be recalled |
| Delete | Permanently delete a draft, or delete an alert. It cannot delete a published listing |
| Organize | Mark enquiries as read and set their status |

Your assistant should show you the details and ask you before it publishes, sends, deletes or changes something public.

It cannot see your password, make payments, buy ads or change your account. It can show what each plan costs; anything paid is confirmed by you on oyenhomes.com.

## Privacy and control

You choose the permissions when you connect. What your assistant reads is handled under its own privacy policy. Disconnect at any time at [oyenhomes.com/assistants](https://oyenhomes.com/assistants). See the [privacy policy](https://oyenhomes.com/legal/privacy) and [terms](https://oyenhomes.com/legal/terms).

Oyen Homes is a newer marketplace, free to list on in any country, and many places have no homes yet. It is not an MLS, so keep your other listings running too.

Help: [oyenhomes.com/assistants](https://oyenhomes.com/assistants)

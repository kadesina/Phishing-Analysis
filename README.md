
# Phishing Report

## Scenario

CoCanDa, a planet known as "The Heaven of the Universe," has been having a bad year. A series of riots have taken place across the planet due to the frequent abduction of its citizens, known as CoCanDians, by a mysterious force.

CoCanDa's Planetary President arranged a war room with some of the brightest minds and military leaders to develop a solution. Shortly after the meeting concluded, the President was informed that his daughter had disappeared.

CoCanDa agents stationed across multiple planets were working day and night to locate her. Two days passed without any updates, ransom demands, or clues regarding the whereabouts of the missing people.

On the third day, a CoCanDa representative, an Army Major stationed on Earth, received an email.

## Findings

| Field | Details |
|---|---|
| Time | 26 January 2021, 06:41:18 UTC |
| IOC Domain | `pashter[.]com` |
| IOC IP | `93.99.104.210` |
| Filename | `puzzleToCoCanDa.PDF` |
| Attachment Type | ZIP archive disguised as a PDF |
| Sender | `bill.jobs[@]microapple.com` |
| Recipient | `themajoronearth@gmail.com` |
| Reply-To | `negeja3921[@]pashter[.]com` |
| Email Subject | A Hope to CoCanDa |
| Email Service | `emkei[.]cz` |

**Attached Files:**

- `Daughterscrown[.]JPEG`
- `GoodJobMajor[.]PDF`
- `money[.]xlsx`

## Investigation Summary

In this fictional scenario, an email was sent to the Army Major of CoCanDa. The email contained files with encoded messages revealing information about the whereabouts of the President's daughter. An email analysis was conducted, and the findings were documented.

## Who?

- **Attacker:** Pastero Negeja
- **Attacker Email:** `negeja3921[@]pashter[.]com`
- **Sender Email:** `bill.jobs[@]microapple.com`
- **Recipient:** `themajoronearth[@]gmail.com`

## What?

- A suspicious email was sent to the Army Major.
- The email contained Base64-encoded content and attachments with information about the President's daughter.

## When?

- 26 January 2021, 06:41:18 UTC.

## Why?

- The suspected motive was to kidnap the President's daughter for ransom.

## How?

- The attacker sent an email using a fake mailer service called [Emkei.cz](https://emkei.cz/).
- A different Reply-To email address was configured to redirect responses to the attacker's email address.

## Recommendation

- Block the malicious sender's IP address through the admin console and report it to cybersecurity professionals using platforms such as VirusTotal.
- Review and update existing email security policies.
- Search for the sender's email address to determine whether other representatives received the same message.
- Remove the malicious email from any other users' inboxes.
- Isolate the recipient's device if any links were clicked or suspicious attachments were opened.

## Tools

- Notepad++
- CyberChef
- ExifTool
- Windows PowerShell

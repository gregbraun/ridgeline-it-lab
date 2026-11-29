# Ridgeline IT Lab: Windows Server, Ticket by Ticket

A free, hands-on Windows Server course built around a fictional company.

You play the new IT administrator at **Ridgeline Precision Manufacturing**, a 62-person machine shop in Aurora, Illinois. You build its network from nothing in your own home lab, one realistic help-desk ticket at a time.

**Website:** https://gregbraun.github.io/ridgeline-it-lab/

## What's inside

| File | What it is |
| --- | --- |
| [Ridgeline-IT-Lab.pdf](Ridgeline-IT-Lab.pdf) | The lab notebook: the company, its people, technical standards, and Tickets 1 to 4 with full walkthroughs |
| [Ridgeline-Audio-Lesson-1.pdf](Ridgeline-Audio-Lesson-1.pdf) | Audio lesson 1: Building the Foundation (domains, Active Directory, DNS, Hyper-V) |
| [Ridgeline-Audio-Lesson-2.pdf](Ridgeline-Audio-Lesson-2.pdf) | Audio lesson 2: Organizing People and Access (OUs, users, groups, onboarding) |
| [Ridgeline-Audio-Lesson-3.pdf](Ridgeline-Audio-Lesson-3.pdf) | Audio lesson 3: File Servers and Permissions (shares, NTFS, backups) |
| [ridgeline-users.csv](ridgeline-users.csv) | The user list for Ticket 2 |

Each ticket includes a step-by-step walkthrough (the clicking way and the PowerShell way), the reasoning behind every setting, notes on how real companies do it differently, a troubleshooting table, and practice questions in the style of Microsoft's AZ-802 Windows Server exam.

The audio lessons are written to be listened to. On an iPhone, open the PDF and use Speak Screen (Settings, Accessibility, Spoken Content), then swipe down from the top with two fingers.

## The tickets

1. **Stand up the domain:** Hyper-V, Windows Server 2025, Active Directory, DNS
2. **Organize Ridgeline:** OUs, groups, bulk user creation, password policy, delegation
3. **Onboarding and offboarding:** template accounts, disabling a departing employee, Recycle Bin recovery
4. **File server and payroll lockdown:** shares, NTFS permissions, access-based enumeration, quotas, shadow copies

More tickets (DHCP, Group Policy, a stolen laptop, backups, a second domain controller, and break-fix scenarios) are on the way.

## Who it's for

The course assumes CompTIA A+ and Network+ level knowledge: IP addressing, basic DNS, and PC hardware. It explains servers, Active Directory, and permissions from the ground up.

- **Newer to IT?** Review networking basics first.
- **Already working in IT?** Skip the walkthroughs, treat each ticket as a challenge, and compare your approach afterward.
- **Experienced admin?** You may do things differently. There's usually more than one right way.

## What you need

- A PC with 6 or more processor cores, 32 GB of RAM, an SSD, and Windows 11 Pro (for Hyper-V)
- The free Windows Server 2025 and Windows 11 Enterprise evaluations from the Microsoft Evaluation Center
- Optional: a few old laptops and an inexpensive network switch

## How this course was made

Written with AI assistance (Claude, by Anthropic) and tested ticket by ticket in a real home lab. Found a step that doesn't work? Open an issue on this repo.

## Fine print

Ridgeline Precision Manufacturing and its employees are fictional. This course isn't affiliated with or endorsed by Microsoft. Product names belong to their owners. The practice questions are original and aren't real exam questions.

Shared under the [Creative Commons Attribution-NonCommercial 4.0 license](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it with credit, but not sell it.

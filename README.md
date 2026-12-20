# Hi, I’m Anurag Singh

**Full-stack developer · B.Tech Computer Science, GLA University · Class of 2028**

[LinkedIn](https://www.linkedin.com/in/anurag-singh-121733238/) · [Portfolio](https://portfolio-i5bp.vercel.app/) · [LeetCode](https://leetcode.com/u/Anurag151206/)

I’m based in Agra, India. My strongest area is frontend development, and I’m learning more about the backend through two projects I’m building. In MailPulse, I’m working on how to spot important emails across different inboxes. In DevConnect, I’m exploring how to match developers with teams they have time to join.

One thing I want from both apps is a clear answer to “Why am I seeing this?” That means showing the words that flagged an email or the skills behind a project recommendation.

I’m looking for a **paid software engineering internship during my sixth semester or summer 2027**, especially in full-stack or frontend development.

## What I’m building

### [MailPulse](https://github.com/singhanurag0317-bit/mailpulse) — Keeping track of hiring emails

An assessment invite can get buried under job alerts, especially when you use more than one Gmail account. MailPulse brings those inboxes together and highlights messages that may need a response.

The part I find most interesting is how it handles misleading emails. A delivery failure can quote the original application, so a simple keyword search might count a bounced email as a successful submission. MailPulse checks for delivery failures first and shows the phrase behind each suggestion. You review the original email before updating your application tracker.

**Built with** TypeScript, Next.js, the Gmail API and Supabase Postgres

[See the sample inbox](https://github.com/singhanurag0317-bit/mailpulse/blob/main/docs/next-steps.webp) · [Explore the shared scoring logic](https://github.com/singhanurag0317-bit/mailpulse/tree/main/packages/shared)

### [DevConnect](https://github.com/singhanurag0317-bit/DevConnect) — Finding teammates for a project

Knowing React might make you a good fit for a project, but it doesn’t tell you whether the team needs a frontend developer or whether you have enough time to join. DevConnect ranks projects using skills, preferred role and weekly availability. Each match includes a breakdown so you can decide whether to reach out.

Behind the scenes, the tricky part is handling the last open spot. When a project owner approves a request, MongoDB checks ownership, request status and remaining capacity in a single update. If two approvals arrive together, only one can claim the last spot.

**Built with** Node.js, Express, EJS and MongoDB

[See the matching board](https://github.com/singhanurag0317-bit/DevConnect/blob/main/docs/matching-preview.webp) · [Read how the score works](https://github.com/singhanurag0317-bit/DevConnect/blob/main/docs/MATCHING.md)

## Open source

During **GirlScript Summer of Code 2026**, I contributed to projects ranging from e-commerce to fitness and legal research. Here are three merged pull requests that show different sides of my work.

| Pull request | What I changed |
| --- | --- |
| [Cara #5762](https://github.com/janavipandole/Cara/pull/5762) | Fixed a bug that let customers cancel orders after shipping. I updated the API and order history page, then added regression tests for both. |
| [SpectraX #592](https://github.com/Somil450/spectrax_1/pull/592) | Built an SVG dial that displays joint angles in real time during a workout. |
| [NyayaVanni #582](https://github.com/choudharyms/NyayaVanni/pull/582) | Added PNG export for a legal knowledge graph and kept the zoom controls and minimap out of the downloaded image. |

## What I’m learning

I use **Java** for data structures and algorithms, and **JavaScript and TypeScript** for most of my web work. I build interfaces with React and CSS.

Right now I’m getting deeper into backend development. I’m learning how to keep data consistent when requests arrive at the same time, how to recover from missed updates, and how to write tests that reproduce those failures.

If you’re working on developer tools, email workflows or open-source web apps, I’d love to hear what you’re building. [Connect with me on LinkedIn](https://www.linkedin.com/in/anurag-singh-121733238/).

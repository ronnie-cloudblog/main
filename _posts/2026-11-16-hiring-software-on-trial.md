---
title: "Why Hiring Software Is Being Challenged in Court"
date: 2026-11-16
summary: "A man applied for more than 100 jobs and was rejected every time, sometimes within the hour. I started my career answering calls from people locked out by systems that wouldn't say why. This is the same problem with higher stakes."
---

I started on a service desk. Most calls came from people a system had locked out without telling them why. I could usually find the reason in a minute, because the systems I supported kept one. I have thought about those calls while reading *Mobley v. Workday*.

Derek Mobley is a Black man over 40 who lives with anxiety and depression. He says he applied for [more than 100 jobs](https://www.lawyer-monthly.com/2026/09/workday-faces-class-bid-over-ai-hiring-bias-claims/) through employers that use Workday's hiring software and was turned down every time. Some rejections came within an hour, outside business hours. A federal court found that timing [supported the inference](https://clearinghouse.net/case/44074/) that the rejections were automatic.

He sued in 2023, alleging the screening tools rely on biased training data and screen out applicants who are Black, over 40 or disabled. Workday denies it. The company says its technology [looks only at job qualifications](https://www.shrm.org/in/topics-tools/news/technology/workday-ai-lawsuit-wake-up-call-hr), that employers [keep full control](https://www.law360.com/employment-authority/articles/2492344/workday-can-t-knock-calif-law-claims-out-of-ai-bias-suit), and that [each one sets the tools up differently](https://www.mlex.com/mlex/articles/2548824).

I believe that last part, and it should worry people more than it reassures them. Every access system I have worked on, at companies and at federal agencies, runs the same way. The vendor ships the engine. The customer picks the settings. Then the person who picked them moves on and the settings stay. Ask a year later why a rule exists and often nobody in the building can say. Hiring software has the same parts: a vendor's scoring model and an employer's choices about which answers knock an applicant out and what score moves a résumé forward.

In my field a denial nobody can explain gets written up as a finding, and someone is assigned to fix it. Hiring tools are not held to that. I have yet to hear a good reason why.

The court record describes tools that [score, sort, rank and screen](https://www.mealeys.com/mealeys/mealeys-employment/articles/2342146/judge-certifies-collective-action-in-workday-ai-hiring-suit) applicants before a recruiter opens the file. In 2024 the judge held that a vendor doing that work can be treated as the employer's agent. In 2025 she let applicants over 40 proceed as a group.

By Workday's own account in court, its software was used to reject [1.1 billion applications](https://www.proskauer.com/insights/get-pdf/28940) in the period at issue. One industry report says [more than 90% of companies](https://www.recruitingnewsnetwork.com/posts/workdays-ai-lawsuit-keeps-spotlight-on-ai-powered-recruiting-as-case-works-through-courts) now use AI somewhere in hiring. A recruiter with a bias hurts the applicants in front of him. A bad setting hurts everyone who applies anywhere that setting is copied.

Few places require anyone to check. New York City requires a bias audit of [automated hiring tools](https://www.fmglaw.com/?p=42012). Colorado [dropped a similar duty](https://www.hunton.com/privacy-and-information-security-law/colorado-ai-act-amended-and-effective-date-delayed) in May, and Virginia's bill was [vetoed](https://www.davispolk.com/index%2Ephp/insights/client-update/virginia-governor-vetoes-ai-bill-targeting-algorithmic-discrimination) last year. That leaves the buyers. I have sat on the customer side of vendor meetings. Vendors answer the questions customers ask, and few customers ask to see audit results.

Saying a person should review rejections is the easy part. Here is how I would set it up, using the rules that already govern who gets into a company's systems.

The person who can reverse a rejection should not be the person who configured the screen. In access work that is separation of duties: whoever wrote a rule doesn't get to grade it.

That reviewer needs three things the applicant never sees: the rule or score that knocked the application out, the setting behind it and the date someone last approved that setting. If the system can't produce all three, the rejection shouldn't count as a decision.

No one can review every rejection when a posting draws thousands of applicants, so I wouldn't try. I would pull a random sample each month, plus every rejection caused by a knockout question, and compare pass rates for applicants over 40, by race and by disability where applicants chose to report it. Auditors who test access controls work the same way. They don't check every account. They pull enough to see whether the rules still do what they were meant to do.

Every knockout rule would also get a named owner and an expiration date. When the date comes, someone signs off again or the rule turns off. That one habit fixes the problem I described above: the rule nobody in the building can explain.

On March 9 a judge will hear whether Black applicants, women, applicants over 40 and applicants with disabilities can [sue as classes](https://blogs.duanemorris.com/classactiondefense/?p=3273). No court has ruled on whether the software discriminated, and I don't know what anyone at Workday intended. I would ask what the results were and who checked.

If you are applying for work now:

- Keep a log of every application: date, time, employer, and when the rejection came. The timing of Mobley's rejections became evidence.
- Ask whether software screens applications and whether a person can review yours.
- If you have a disability you can ask for an accommodation in the hiring process, including a different way to be assessed.
- A discrimination charge goes to the EEOC and has a deadline: 180 days from the act, 300 in many states.
- Anyone who asks for money, gift cards or a bank login before you start is running a scam.

A church, a fraternity, a sorority or a job program can keep one shared log for its members. Pooled records show a pattern that one person's cannot.

## Sources
{: .sources-head}

- [Civil Rights Litigation Clearinghouse: Mobley v. Workday case file](https://clearinghouse.net/case/44074/)
- [Mealey's: Judge certifies collective action in Workday AI hiring suit](https://www.mealeys.com/mealeys/mealeys-employment/articles/2342146/judge-certifies-collective-action-in-workday-ai-hiring-suit)
- [Proskauer: Court grants conditional certification in Mobley v. Workday](https://www.proskauer.com/insights/get-pdf/28940)
- [Lawyer Monthly: Workday faces class bid over AI hiring bias claims](https://www.lawyer-monthly.com/2026/09/workday-faces-class-bid-over-ai-hiring-bias-claims/)
- [Duane Morris: Applicants seek class certification in Mobley v. Workday](https://blogs.duanemorris.com/classactiondefense/?p=3273)
- [MLex: Workday fights class certification](https://www.mlex.com/mlex/articles/2548824)
- [Law360: Workday can't knock California claims out of AI bias suit](https://www.law360.com/employment-authority/articles/2492344/workday-can-t-knock-calif-law-claims-out-of-ai-bias-suit)
- [SHRM: The Workday AI lawsuit](https://www.shrm.org/in/topics-tools/news/technology/workday-ai-lawsuit-wake-up-call-hr)
- [Recruiting News Network: AI in hiring](https://www.recruitingnewsnetwork.com/posts/workdays-ai-lawsuit-keeps-spotlight-on-ai-powered-recruiting-as-case-works-through-courts)
- [Freeman Mathis & Gary: June 2026 ruling and state hiring laws](https://www.fmglaw.com/?p=42012)
- [Hunton: Colorado AI Act amended](https://www.hunton.com/privacy-and-information-security-law/colorado-ai-act-amended-and-effective-date-delayed)
- [Davis Polk: Virginia governor vetoes AI bill](https://www.davispolk.com/index%2Ephp/insights/client-update/virginia-governor-vetoes-ai-bill-targeting-algorithmic-discrimination)
- [WHRO: Most AI legislation in Virginia tabled until 2027](https://www.whro.org/virginia-government/2026-02-24/most-artificial-intelligence-legislation-in-virginia-was-tabled-until-2027)
- [FTC: Proposed policy statement on personalized pricing](https://www.ftc.gov/news-events/news/press-releases/2026/08/ftc-seeks-comment-enforcement-policy-statement-regarding-personalized-pricing)
{: .sources}

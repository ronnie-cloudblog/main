---
title: "When Facial Recognition Identifies the Wrong Person"
date: 2026-09-21
summary: "I have worked alert queues where the tool said breach and the facts said otherwise. Robert Williams was arrested because nobody did the checking that comes after the alert."
---

I have worked security alert queues. One alert I remember was labeled a successful brute force attack on a domain controller. That label means someone guessed a password and got in. It took a few hours of pulling logs to learn it was an employee's own laptop retrying an old password until the new one went through. The tool was loud and wrong. Nobody was harmed, because checking came before acting.

Robert Williams did not get that. In January 2020 Detroit police arrested him at his home [in front of his wife and two young daughters](https://findbiometrics.com/detroit-police-change-frt-policies-after-wrongful-arrest-settlement) and held him about 30 hours. The charge was stealing watches from a Shinola store in 2018. A face recognition search had flagged his driver's license photo as a possible match to the man on the store video. A security contractor then picked his photo from a lineup of six. He was not the man.

A face search returns a ranked list of people who look somewhat like the photo. It will produce that list from a blurry frame as readily as a clear one, and the top name looks like an answer. It is an alert. Detectives in Detroit treated it as an identification and built the rest of the case on it.

Williams sued. In June 2024 the city [settled](https://www.techspot.com/news/103653-new-rules-detroit-police-after-wrongful-arrest-prompts.html) for \$300,000 and changed its rules. Officers can no longer arrest on a face recognition result alone, or on a lineup that follows one. The department agreed to [audit every case since 2017](https://www.cbsnews.com/detroit/news/detroit-police-to-change-use-of-facial-recognition-technology-after-man-wrongfully-arrested) where a face search led to a warrant.

He was one of [three Black people](https://www.wptv.com/us-news/detroit-police-can-no-longer-make-arrests-based-only-on-facial-recognition-results-after-lawsuit) wrongfully arrested in Detroit this way. The ACLU has counted [more than a dozen](https://www.acluga.org/news/more-than-a-dozen-wrongful-arrests-due-to-police-reliance-on-facial-recognition-technology/) such arrests nationwide and told the Justice Department in 2024 that [every publicly known case](https://assets.aclu.org/live/uploads/2024/01/ACLU-Comment-re-EO-14074-Sec-13e-1.19.2024.pdf) involved a Black person. Federal testing in 2019 found many algorithms were up to 100 times more likely to misidentify Black and Asian faces than white men's. Some newer ones have narrowed the gap.

So the tool errs more often on us, and then people skip the step that would catch the error. Fixing the first problem is the vendors' job. The second belongs to every department that uses the tool, and it costs nothing but time.

Where I work, an analyst who disabled an account because a tool said so, without looking, would be corrected the same day. An arrest is a far heavier action than disabling an account. The standard for checking should be higher, and in most cities there is no written standard at all. A person arrested this way may never learn a face search was involved.

Detroit's rules are now the strictest in the country, and they exist because one man sued. I would rather other cities adopt them before their own lawsuit.

What I would ask a police department or a city council:

1.  Do you use face recognition, and whose?
2.  Which photo databases does it search?
3.  Can a match, or a match plus a lineup, support an arrest?
4.  Are defendants told when a face search was used?

What you can do:

- Ask your council member whether local police use it. Many departments have never said.
- If someone in your family is arrested on an identification you know is wrong, have the lawyer ask in writing whether face recognition was used.
- At a store, a venue, or an airport gate you can usually decline a face scan and show ID.

## Sources
{: .sources-head}

- [ACLU: Comment to the Justice Department on face recognition, January 2024](https://assets.aclu.org/live/uploads/2024/01/ACLU-Comment-re-EO-14074-Sec-13e-1.19.2024.pdf)
- [ACLU: More than a dozen wrongful arrests due to police reliance on face recognition](https://www.acluga.org/news/more-than-a-dozen-wrongful-arrests-due-to-police-reliance-on-facial-recognition-technology/)
- [Michigan Public: Wrongful facial recognition arrest in Detroit leads to landmark settlement](https://www.michiganpublic.org/criminal-justice-legal-system/2024-06-28/it-didnt-make-sense-at-all-wrongful-facial-recognition-arrest-leads-to-landmark-settlement)
- [CBS News Detroit: Detroit police to change use of facial recognition technology](https://www.cbsnews.com/detroit/news/detroit-police-to-change-use-of-facial-recognition-technology-after-man-wrongfully-arrested)
- [TechSpot: New rules for Detroit police after wrongful arrest](https://www.techspot.com/news/103653-new-rules-detroit-police-after-wrongful-arrest-prompts.html)
- [EPIC: Comments to the U.S. Commission on Civil Rights on face recognition](https://epic.org/documents/comments-of-epic-to-u-s-commission-on-civil-rights-on-facial-recognition-technology/)
{: .sources}

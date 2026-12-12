---
layout: project
title: MAE 4300 Engineering Ethics Essay
description: A Holistic Analysis of the Boeing 737 Max Incident
technologies: [Google Docs]
image: /assets/images/boeing_737max.jpg
---

# Beyond Compliance: Engineering Ethics in the Boeing 737 MAX Crashes

## Background

The 737 MAX had larger engines in a different location and software designed to keep the handling characteristics of the aircraft similar to those of previous 737s. That software was the Maneuvering Characteristics Augmentation System (MCAS), which would command nose-down stabilizer trim if it sensed an elevated angle of attack (AOA). On both Lion Air Flight 610 (October 29, 2018) and Ethiopian Airlines Flight 302 (March 10, 2019), erroneous AOA sensor data resulted in MCAS being activated repeatedly. 346 people died as a result. The erroneous data also triggered a stick shaker and produced conflicting indications of airspeed and altitude, so the flight crews were presented with a number of alerts at once. The trim could be stopped by moving the STAB TRIM CUTOUT switches, but neither crew did so in time [1]. This essay looks at the ethical responsibilities that were at issue, who they were owed to, and what would have prevented the outcome, using the Luegenbiehl framework and the ASME Code of Ethics.

## Ethical Issues and Scope

I started with ten “Should…” questions: passenger awareness, pilot training, FAA involvement, testing, software fixes for hardware issues, competition, documentation, and public disclosure. I narrowed them to three:

1. Should the FAA allow Boeing to regulate its own products?
2. Should Boeing be allowed to withhold or remove necessary safety information from the documentation?
3. Should Boeing be prioritizing market competition and production schedules over public safety?

These are the ones that trump the others because they are upstream. A question such as “should hardware problems be solved with software?” is a design choice, a choice that was made within a certification system and a competitive environment that was perfectly happy to make that choice. The three issues above determine who makes the call (issue 1), what the pilots and the regulators are told (issue 2), and what the objectives are (issue 3). They also operate from different perspectives: the regulatory structure, the information and power asymmetry, and the incentives and trade-offs.

The evidence for each is well documented:

- **Self-certification.** The FAA certified the MAX as a derivative of the 737-800, with the bulk of the review focused on the changes and the work on those changes being passed down to Boeing people. Reviewing the individual changes is not the same as reviewing the complete aircraft that the pilots and passengers are flying [3].
- **Information.** Boeing had classified an uncommanded MCAS activation as a “major” hazard and had assumed that pilots would recognize and respond to it. Its simulator work was focused on uncommanded trim and did not include all of the associated alerts. The NTSB found that these assumptions did not take into account the possibility of multiple flight deck alerts occurring at the same time [1]. Pilots’ documentation and training did not place any emphasis on MCAS.
- **Competition.** In 2016, Boeing engineers were talking about the possibility of MCAS being activated repeatedly to the point where the pilot was in effect fighting the system. That wasn’t considered a real requirement violation and wasn’t something that was tested during certification [2]. There was also a commercial motivation on Boeing’s part not to have to add any simulator training for the new aircraft [2].

## Assumptions and Definitions

Some things we just don’t know. With regard to pilot training, I’m assuming that a large number of pilots got very limited MCAS training, as it wasn’t really a focus in the manuals or in the transition training. With regard to the engineers, I’m assuming they were under pressure to meet certification and production schedules and so would have been less likely to question the design. With regard to the FAA, I’m assuming it was very reliant on Boeing’s own analysis, which is exactly what the Department of Transportation’s Inspector General described in its report [3]. All of that is consistent with the findings after the accidents and the pattern of concern that we’ve seen internally.

Value-laden terms also need clarifying, because different definitions change the verdict:

- **Safety.** Boeing would define it as meeting the certification requirements and operating safely in the normal conditions of service. The victims’ families would define it as the avoidance of all reasonably foreseeable harm before the aircraft enters service. The FAA would define it as the demonstration of airworthiness through testing, certification, and risk assessment. Under the first definition, Boeing was largely successful. Under the second, it was not. I go with the second, as compliance is a means to safety rather than proof of it.
- **Adequate pilot training.** For Boeing, that’s enough information to get the aircraft flown without necessarily blowing the training budget. For the families, that’s enough to identify a dangerous malfunction and know what to do in an emergency. The FAA definition is somewhere in between: practical training to enable safe operation, including the ability to respond to relevant failures.
- **Raising engineering issues.** Boeing could be using its established channels, juggling the demands of schedule and production. Families would be concerned about serious safety issues being rectified before any passengers are at risk. The FAA would be concerned about transparent reporting and independent investigation.
- **Organizational pressure.** Boeing has competing demands to manage as it goes about delivering a competitive product. Families want an explanation, not an excuse. The FAA has incentives and relationships that can in fact undermine the independence of its own evaluation.
- **FAA oversight.** Boeing would go through a review process to demonstrate compliance (including the ability to delegate). The families would see independent protection of the flying public, including the ability to question manufacturers’ claims.

## Ethical Analysis

**Issue 1: Self-regulation.** The risk was on the passengers, the pilots, the crews, and the families of the victims. The decision-making power was with Boeing and the FAA leadership (with Congress). The relevant ASME standards are using knowledge and skill to advance human welfare, holding paramount the safety, health, and welfare of the public (Canon 1), and acting as a faithful agent of an employer while maintaining professional integrity [4]. That’s where the conflict arises when the engineer’s employer is in a position to benefit from a fast approval. The reviewers who are being delegated to do the work are working for the company they are reviewing. Public safety must be paramount. The FAA should have meaningful independent review of safety-critical systems, and delegation should never be used as a substitute for regulatory accountability.

**Issue 2: Withholding information.** Pilots, crews, and passengers all rely on documentation that they cannot themselves verify. The relevant ASME standards are being absolutely honest and objective, with the public interest in safety uppermost. Engineers issue public statements in a truthful manner and avoid any conflict of interest [4]. The issue is of course the conflict between the need to protect proprietary information and the need to keep training costs down on the one hand, and the need to give the pilots and the regulators what they need on the other. Safety and truth in communication are the overriding considerations. The pilots and the regulators have to be given the full and accurate safety information that they need. The hierarchy applies in full to any system whose operators cannot see inside it.

**Issue 3: Competition over safety.** The passengers, the pilots, and the crews are the primary stakeholders. The employees, the airlines, and the shareholders are the secondary stakeholders. The executives, the engineers, and the FAA regulators are the ones who make the call. There are absolutely real pressures around cost and time to market, but Canon 1 is above all production targets, market share, and cost savings. That ordering is absolutely non-negotiable in life-critical systems, as the people who are at risk have no say in the trade-off.

## Constraints and Solutions

The ideal resolution is that the engineers simply won’t approve a system that doesn’t meet public safety standards. Several real constraints may reasonably excuse individuals and organizations from that ideal:

- **Organizational pressure and job security.** To refuse to certify would be a career killer in a culture that prized the schedule and the profit.
- **Regulatory ambiguity.** The delegation of responsibility was such that the engineers were left to assume that meeting the minimum requirements was sufficient, or that the FAA would pick up anything they’d missed.
- **Information silos and limited influence.** The engineers working on the individual subsystems didn’t have a full picture of the MCAS risks and would have expected their individual concerns to be simply ignored.
- **Economic pressure.** The competition and the customer demands meant that avoiding retraining and getting the aircraft to market as quickly as possible was the way to go.

These constraints explain the failures, but they don’t absolve us of responsibility. Prevention is possible at three levels.

- **Individual.** Training in the area of employer loyalty versus public safety, a robust network of professional colleagues (e.g., ASME), and a habit of meticulously documenting your concerns would all go a long way to helping an engineer make the right call under pressure.
- **Organizational.** Independent safety review boards with the power to block certification, transparency across the engineering teams, protection for those who raise issues, and a culture that rewards long-term safety over short-term profit would deal with the pressures behind the first, third, and fourth of the constraints.
- **Systemic.** The FAA should continue to have independent oversight of safety-critical systems and restrict the amount of delegation to Boeing. International regulators should be in a position to challenge FAA certification decisions that are based solely on a single country’s assessment. Industry standards should be such that safety is not a competitive disadvantage. Congress took a step in that direction with the Aircraft Certification, Safety, and Accountability Act of 2020, which reformed the delegation regime and enhanced whistleblower protections.

## Conclusion

The MAX accidents were not the product of a single bad decision. They emerged from a certification system that let the manufacturer vouch for itself, documentation that gave pilots an incomplete picture, and commercial incentives that rewarded speed. Treating compliance as the finish line let each of these look acceptable on its own. The ASME Code points to the correct priority: the public’s safety comes first, and no deadline or contract outweighs it. For engineers, that means treating safety as a design constraint across technical choices, organizational processes, and regulatory relationships, and not as a milestone to be passed.

## References

- [1] National Transportation Safety Board (NTSB), *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, Safety Recommendation Report, September 26, 2019.
- [2] U.S. House Committee on Transportation and Infrastructure, *Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*, September 2020.
- [3] U.S. Department of Transportation, Office of Inspector General, *Weaknesses in FAA’s Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*, February 23, 2021.
- [4] American Society of Mechanical Engineers (ASME), *Code of Ethics of Engineers*, Policy P-15.7.

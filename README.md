# WISP checklist for tax and accounting firms (IRS Pub 4557, Pub 5708, FTC Safeguards Rule)

A free, sourced checklist of what a Written Information Security Plan (WISP) for a tax or accounting practice covers. Every item links to the rule or IRS publication it comes from, so you can read the source yourself.

**Checked on:** December 12, 2026, against 16 CFR Part 314 (eCFR, current), IRS Publication 4557 (Rev. 6-2024), IRS Publication 5708 (Rev. 8-2024) and Form W-12 (Rev. 10-2026).

Maintained by [CPA Security](https://cpa-security.com/?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-home), a registered fictitious name of Call Center Options, LLC. We sell WISP software for tax firms; this checklist is free to use without it. It is general information, not legal advice. For your firm's situation, ask your attorney or tax advisor.

## Why tax preparers need a WISP

Form W-12 (Rev. 10-2026), line 11, "Data Security Responsibilities", which preparers sign when they renew a PTIN:

> "I am aware that paid tax return preparers are required by law to create and maintain a written information security plan that provides data and system security protections for all taxpayer information. See IRS Publication 5708 and 4557 for more information about your responsibilities."

Source: [Form W-12](https://www.irs.gov/pub/irs-pdf/fw12.pdf). The rule behind it is the FTC Safeguards Rule, [16 CFR Part 314](https://www.ecfr.gov/current/title-16/part-314). IRS Publication 5708 is a guide and sample plan for writing one: [Pub 5708](https://www.irs.gov/pub/irs-pdf/p5708.pdf).

## How to read this list

- **Rule:** an element of 16 CFR 314.4. These are requirements of the Safeguards Rule.
- **IRS:** a recommendation from Publication 4557 or 5708. The IRS publications are guidance; the rule's text is the requirement.
- **Small-firm note:** under [16 CFR 314.6](https://www.ecfr.gov/current/title-16/part-314/section-314.6), sections 314.4(b)(1), (d)(2), (h) and (i) "do not apply to financial institutions that maintain customer information concerning fewer than five thousand consumers." Those items are marked *(not under 5,000 consumers)*. Many small firms still do them.

## 1. People and responsibility

- [ ] Name one Qualified Individual who oversees and enforces the security program. They can be on staff or at a service provider; if a provider, the firm keeps responsibility and names a senior person to oversee them. Rule: [314.4(a)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(a))
- [ ] The Qualified Individual reports in writing at least once a year to the owners or a senior officer, on the program's status and material matters. Rule: [314.4(i)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(i)) *(not under 5,000 consumers)*

## 2. Risk assessment

- [ ] Base the program on a risk assessment of reasonably foreseeable internal and external risks to client information, and how well current safeguards control them. Rule: [314.4(b)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(b))
- [ ] Write it down, with criteria for rating risks, for judging your systems, and for how each risk will be reduced or accepted. Rule: [314.4(b)(1)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(b)(1)) *(not under 5,000 consumers)*
- [ ] Repeat the risk assessment periodically. Rule: [314.4(b)(2)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(b)(2))

## 3. Access and logins

- [ ] Only authorized users can get in, and each sees only the client information their job needs. Review this periodically. Rule: [314.4(c)(1)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(1))
- [ ] Multi-factor authentication for anyone accessing any information system, unless the Qualified Individual approves an equivalent or stronger control in writing. Rule: [314.4(c)(5)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(5))
- [ ] Password length. IRS: "Use a minimum of eight characters; consider minimum of 16 characters for an administrator's password." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 6
- [ ] When someone leaves. IRS: "Prevent terminated employees from accessing customer information by immediately deactivating their passwords and user names and taking other appropriate measures." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 15
- [ ] Remote access. IRS: "Use of multi-factor authentication (discussed earlier) and a secure Virtual Private Network (VPN) should be minimum standards for remote access to the firm's office network." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 7

## 4. Devices, data and encryption

- [ ] Keep a list of the data, people, devices, systems and facilities the firm relies on, managed by how important they are. Rule: [314.4(c)(2)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(2))
- [ ] Encrypt client information at rest and in transit over external networks, or use compensating controls the Qualified Individual reviews and approves. Rule: [314.4(c)(3)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(3))
- [ ] IRS: "Encrypt all sensitive files/emails, especially those with the taxpayer's personally identifiable information, and use strong password protections." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 4
- [ ] IRS: "Install anti-malware/anti-virus security software on all devices (laptops, desktops, routers, tablets and phones) and keep software set to automatically update." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 4
- [ ] IRS: "Use password-activated screen savers to lock employee computers after a period of inactivity." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 14
- [ ] Office Wi-Fi. IRS: "Use Wi-Fi Protected Access 3 (WPA-3)." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 7. Sample plan text: "If open Wi-Fi for clients is made available (guest Wi-Fi), it will be on a different network and Wi-Fi node from the Firm's Private work-related Wi-Fi." [Pub 5708](https://www.irs.gov/pub/irs-pdf/p5708.pdf), p. 11
- [ ] Personal and business use. Sample attachment: "Use separate personal and business computers, mobile devices, and email accounts". [Pub 5708](https://www.irs.gov/pub/irs-pdf/p5708.pdf), p. 20
- [ ] Portable drives. IRS: "Avoid attaching USB drives and external drives with client data to public computers." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 7
- [ ] Backups. IRS: "Consider a monthly backup schedule, or more often during the filing season." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 12
- [ ] Apps you build in-house follow secure development practices; apps you buy are evaluated for security. Rule: [314.4(c)(4)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(4))
- [ ] A change-management procedure. Rule: [314.4(c)(7)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(7))
- [ ] Monitor and log what authorized users do, to detect unauthorized access or tampering. Rule: [314.4(c)(8)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(8))

## 5. Paper records and disposal

- [ ] IRS: "Store records in a room or cabinet that is locked when unattended." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 15
- [ ] Securely dispose of client information no later than two years after it was last used for that client, unless it is needed for business, required by law, or targeted disposal isn't reasonably feasible. Review the retention policy periodically. Rule: [314.4(c)(6)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(c)(6))

## 6. Testing

- [ ] Regularly test or monitor that the key safeguards work, including detection of attacks. Rule: [314.4(d)(1)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(d)(1))
- [ ] Without continuous monitoring: a penetration test every year and vulnerability assessments at least every six months, and after material changes. Rule: [314.4(d)(2)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(d)(2)) *(not under 5,000 consumers)*

## 7. Staff training

- [ ] Security awareness training for staff, updated to reflect the risks the assessment found. Rule: [314.4(e)(1)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(e)(1))
- [ ] Qualified security people (staff or a provider) and keeping their knowledge current. Rule: [314.4(e)(2)-(4)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(e))
- [ ] Clients. IRS: "Educate clients about the availability of the Identity Protection PIN for taxpayers." [Pub 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf), p. 5

## 8. Service providers

- [ ] Choose providers that can protect client information, require it in the contract, and reassess them periodically. Rule: [314.4(f)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(f))

## 9. Incidents

- [ ] A written incident response plan: goals, internal process, roles and decision authority, communications, fixing weaknesses, documentation, and review after an incident. Rule: [314.4(h)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(h)) *(not under 5,000 consumers)*
- [ ] Notify the FTC as soon as possible, and no later than 30 days after discovery, of a notification event involving the information of at least 500 consumers. Rule: [314.4(j)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(j))

## 10. Keep it current

- [ ] Evaluate and adjust the program after testing results, material business changes, new risk assessments, or anything else that may materially affect it. Rule: [314.4(g)](https://www.ecfr.gov/current/title-16/part-314/section-314.4#p-314.4(g))

## Free tools and more reading from CPA Security

- [Email security check for tax firms](https://cpa-security.com/email-check?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-email-check): free check of your domain's email security settings.
- [Safeguards Rule checker](https://cpa-security.com/safeguards-rule-checker?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-rule-checker): two questions point you to the parts of the rule that bear on your answers, quoted and linked.
- [WISP template for tax preparers: what to include](https://cpa-security.com/insights/wisp-template-tax-accounting-practice-what-to-include?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-wisp-article)
- [WISP software for tax and accounting firms](https://cpa-security.com/wisp-software?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-wisp-software) (paid; plans and prices on [our pricing page](https://cpa-security.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=gh-repo-pricing))

## Corrections

If a source changes or an item is wrong, open an issue with the link and page. We re-check the sources when the IRS revises a publication or the FTC amends the rule, and update the "checked on" date.

## Licence

The text of this checklist is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Quotations from IRS publications and the Code of Federal Regulations are U.S. government works.

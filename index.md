<!--
---
title:  FIRST DNS Abuse SIG
...
-->

# DNS Abuse SIG

## Mission

The Domain Name System (DNS) is a critical part of the Internet, including mapping domain names to IP addresses. Malicious threat actors use domain names, their corresponding technical resources, and other parts of the DNS infrastructure, including its protocols, for their malicious cyber operations. CERTs are confronted with reported DNS Abuse on a continuous basis, and rely heavily on DNS analysis and infrastructure to protect their constituencies. Understanding the international customary norms applicable for detecting and mitigating DNS Abuse from the perspective of the global incident response community is critical for the open Internet’s stability, security and resiliency.

The mission of the DNS Abuse SIG is to aid incident responders and security teams with the language and essential knowledge to combat DNS Abuse.


## Goals & Deliverables

1. Provide a common language and a FIRST-definition of what the global incident response community understands as DNS Abuse in an operational context to protect its constituencies, as well as for purposes of global policy recommendations.
2. Develop and maintain a classification scheme for DNS Abuse.
3. Identify common tools, techniques, and practices of malicious DNS Abuse threat actors.
4. Identify the relevant stakeholders for DNS Abuse detection, prevention, and mitigation.
5. Outline possible best practices for effective detection, prevention, and mitigation of DNS Abuse for the relevant stakeholders.
7. Organize and/or participate in meetings, conferences, and other events on DNS Abuse.


## DNS Abuse Techniques Matrix

The primary publication of the group is the DNS Abuse Techniques Matrix:

 - <a href="DNS-Abuse-Techniques-Matrix_v1.3.pdf">Version 1.3 (PDF)</a> - latest numbered release.
 - <a href="DNS-Abuse-Techniques-Matrix_v1-latest.pdf">Latest working copy (PDF)</a> - includes approved changes since the numbered release.
 - <a href="DNS-Abuse-Techniques-Matrix_v1.1.pdf">Version 1.1 (PDF)</a> - earlier English release.
 - <a href="DNS-Abuse-Techniques-Matrix_v1.1-ja.pdf">Version 1.1 in Japanese (PDF)</a> - translation of the earlier release.

The latest working copy is generated from the Matrix source after changes are reviewed and merged. Numbered releases remain unchanged.

The advice currently takes the form of a matrix indicating whether a specific stakeholder can directly help with a specific technique. By “help”, we mean whether the stakeholder is in a position to detect, mitigate, or prevent the abuse technique. We have organized this information under three tables covering these incident response actions. For example, during an incident involving DNS cache poisoning, the team can go to the mitigation tab and look at the row for DNS cache poisoning, to find which stakeholders they might be able to contact to help mitigate the incident.

Thanks is given in the document, which is the result of collaboration between many people representing a wide of range roles in the DNS industry.

### HTML version

A version has been produced by JPCERT/CC in HTML form, hosted on GitHub:

 - <a href="https://firstdotorg.github.io/dns-abuse-sig/">https://firstdotorg.github.io/dns-abuse-sig/</a>

### Uses of The DNS Abuse Techniques Matrix

The Matrix has been incoporated into other work elsewhere:

 - <a href="https://github.com/MISP/misp-galaxy#first-dns-abuse-techniques-matrix">MISP Galaxy</a>
 - <a href="https://github.com/oasis-open/cti-stix-common-objects/blob/main/extension-definition-specifications/incident-ef7/Incident%20Extension%20Suite.adoc#44-event-type-vocabulary">STIX Event Type Vocabulary</a>


## Meetings and Communication

We currently have a regularly scheduled weekly meeting every two weeks on Thursdays at 16:00 UTC. Please note that this means that local times are affected by daylight savings, so it's one hour later in the summertime. Most regular communication is done through the Slack channel, but we also have a <a href="mailto:dns-abuse-sig@first.org">mailing list</a> for members which is used for more official discussion and in cases where we need to reach the entire SIG.


## Chair

 - Peter Lowe, ZeroFox
 - Vinzenz Vogel, SWITCH

## Founders

 - Carlos Alvarez
 - Trey Darley
 - Merike Kaeo
 - Michael Hausding
 - Jonathan Matkowsky

## Membership and Joining the SIG

FIRST members are automatically approved to join the SIG, and outside members are welcome to apply from the technical and academic communities in research or operational roles that work with DNS and DNS Abuse. Applications from non-FIRST members must be approved by the SIG chairs.

In general, the SIG is a technical group rather than a policy group. Policy items that impact anti-abuse efforts are obviously relevant to SIG work, however the scope of SIG work is primarily technical advice about how to navigate the existing policy landscape.

If you're interested in joining, please check out the <a href="policies">policies page</a>, which includes details on sharing information and our Code of Conduct.

<p class="ui-buttons"><a href="https://portal.first.org/g/DNS%20Abuse%20SIG" class="button color-button animated">Request to Join</a></p>

## CHANGES + other documents

We are tracking changes in <a href="CHANGES">CHANGES.md</a>.

CONTRIBUTORS are being tracked in the <a href="CONTRIBUTORS">CONTRIBUTORS.md</a>.

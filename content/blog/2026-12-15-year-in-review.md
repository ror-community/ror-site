+++ 
title = "ROR in 2026: Year in Review" 
date = "2026-12-15"
draft = false 
tags = ["Community"] 
categories = ["Year in Review"] 
archives = ["2026"]
style = "card-plain" 
banner = "/img/banners/ROR_Banner-green.jpg" 
thumb = "/img/blog/review2026/rory-the-lion-04.jpg" 
images = ['/img/blog/review2026/rory-the-lion-04.jpg']
authors = ["Amanda French", "Maria Gould", "Adam Buttrick", "Joseph Rhoads"] 
description = "The annual ROR-port reflects on the current state of ROR and recaps highlights from 2026: adding over 30,000 new records to the registry, seeing ROR integrated into publishing systems and increased use as a funder identifier, reinforcing ROR's underlying technical infrastructure, releasing a new web search interface, and spending quality in-person time with other members of the ROR community at PIDfest."
doi = "https://doi.org/10.71938/hqqd-ew16"
crosspost = ""
+++ 

<!-- Commonly used content 

{{< figure src="/img/blog/" class="featured-figure" alt="" >}}

{{< callout color="green" icon="fa-info" >}} 
{{< /callout >}}

{{< figure src="/img/blog/" alt="" >}}

{{< youtube id="XXX" title="" class="blog-video" start="" >}}

{{< callout icon="fa-envelope" >}} 
Write us at support@ror.org with any comments or questions.
{{< /callout >}} 
-->

{{< figure src="/img/blog/review2026/rory-the-lion-04.jpg" alt="Adorable little stuffed lion in a ROR t-shirt." class="featured-figure">}} 

The annual ROR-port reflects on the current state of ROR and recaps highlights from 2026: adding over 30,000 new records to the registry, seeing ROR integrated into publishing systems and increased use as a funder identifier, reinforcing ROR's underlying technical infrastructure, releasing a new web search interface, and spending quality in-person time with other members of the ROR community at PIDfest.

## Highlights 

{{< callout icon="no-icon" color="grey" >}} 
[Immeasurable impact](#immeasurable-impact) 

> ROR use is growing and ROR’s impact is undeniable.

[Care in curation](#care-in-curation) 

> The registry added over 30,000 records to ROR in 2026, including over 6,700 funders.

> ROR’s regional coverage of research organizations in Southeast Asia saw the greatest expansion.

> Stable, open, national-level data sources proved immensely valuable for ROR curation this year. 

[Awesome adopters](#awesome-adopters) 

> It was a breakout year for ROR adoption in publishing systems and for ROR use as a funder identifier.

[Technical fortification](#technical-fortification) 

> ROR’s underlying technical infrastructure was fortified this year to future-proof already-strong systems.

> A new search application for the ROR registry enables powerful complex searching in a friendly and well-tested web interface.

[A pretty perfect PIDfest](#a-pretty-perfect-pidfest)

> Going to PIDfest emphasized the diversity of ROR uses and let ROR community members meet in person.

[Working together in 2027](#working-together-in-2027)

> Scholarly infrastructure relies on community.
{{< /callout >}}


## Immeasurable impact 

_**ROR use is growing and ROR’s impact is undeniable.**_

Before exploring the highlights of ROR’s 2026, let’s take a step back and look around to see where ROR is right now more generally. What impact is ROR having, and how can that be assessed? 

The [gallery of ROR integrators](https://ror.org/community/#adopters) currently lists 125 systems that have built ROR capabilities into their platforms, but that number is only a minimum: a lower bound. There are new platforms emerging all the time that use ROR, and many of the platforms that are using ROR are open source systems like Open Journal Systems (OJS), DSpace-CRIS, and InvenioRDM, each of which has dozens or even hundreds of individual installations operated by myriad organizations around the world.

Moreover, ROR isn’t only built into widely-available repository, publishing, and CRIS systems: it’s used for many purposes. Years of conversations with publishers and librarians indicate that ROR is also being used internally by many organizations in custom workflows, where people rely on it for business intelligence, open access deal management, and analytics of all kinds, but such uses are difficult to track and report. 

ROR is also popular in metaresearch, bibliometrics, informetrics, scientometrics, and research on research, as is evident from [the ROR bibliography](https://ror.org/about/impact/#ror-in-published-research), where you’ll see 140 works from 2026 alone that mention ROR, cite ROR, or acknowledge ROR in the methods section. One such work published in *Scientometrics* studies whether research team diversity in Computer Science leads to more highly-cited works (yes, it does); the Materials and Methods section of the article mentions that ROR was one of several data sources ingested to create “a large-scale knowledge base that describes 25 million publications in the field of Computer Science” for analysis.[^1]  

Another way to assess ROR’s impact might be to examine ROR’s increasing role in national research frameworks. ROR is one of five “priority PIDs” in the [Australian National PID Strategy and Roadmap](https://pidroadmap.ardc.edu.au/pids/implement-pids-at-your-organisation); ROR is one of three “gold standard” PIDs in the [Canadian PID Strategy](https://doi.org/10.5281/zenodo.19206680), and ROR is recommended in the section of the [French Open Science Strategy](https://www.enseignementsup-recherche.gouv.fr/en/french-open-science-strategy-2026-2033) that aims to “Consolidate France's position within the European and International Open Science landscape.” 

In short, **ROR’s impact is undeniable**. Year-over-year comparison of ROR IDs in ORCID, DataCite, and especially Crossref records from 2025 to 2026 shows marked increases.[^2] 

| Crossref records with ROR IDs for affiliations | [2025-12-01](https://api.crossref.org/works?filter=has-affiliation-ror-id:t,until-deposit-date:2025-12-01&rows=0) | [2026-12-01](https://api.crossref.org/works?filter=has-affiliation-ror-id:t,until-deposit-date:2026-12-01&rows=0)  | % increase |
| ----- | ----- | ----- | ----- |
| | 185,836 | 847,021 | 356% |

| Crossref records with ROR IDs for funders | [2025-12-01](https://api.crossref.org/works?filter=has-funder-ror-id:t,until-deposit-date:2025-12-01&rows=0) | [2026-12-01](https://api.crossref.org/works?filter=has-funder-ror-id:t,until-deposit-date:2026-12-01&rows=0) | % increase |
| ----- | ----- | ----- | ----- |
| | 114,035 | 448,080 | 293% |

| DataCite records with ROR IDs | [2025-12-01](https://api.datacite.org/dois?query=(creators.affiliation.affiliationIdentifierScheme:ROR+OR+contributors.affiliation.affiliationIdentifierScheme:ROR+OR+fundingReferences.funderIdentifierType:ROR+OR+publisher.schemeUri:%22https://ror.org%22+OR+publisher.publisherIdentifier:*ror*)+AND+created:[2018-08-16+TO+2025-12-01]&affiliation=true&publisher=true&page[size]=0&disable-facets=true) | [2026-12-01](https://api.datacite.org/dois?query=(creators.affiliation.affiliationIdentifierScheme:ROR+OR+contributors.affiliation.affiliationIdentifierScheme:ROR+OR+fundingReferences.funderIdentifierType:ROR+OR+publisher.schemeUri:%22https://ror.org%22+OR+publisher.publisherIdentifier:*ror*)+AND+created:[2018-08-16+TO+2026-12-01]&affiliation=true&publisher=true&page[size]=0&disable-facets=true) | % increase |
| ----- | ----- | ----- | ----- |
| | 40,821,326 | 65,950,774 | 62% |

| [ORCID records with ROR IDs](https://ror.org/about/impact/#ror-ids-in-orcid-metadata) | 2025-12-01 | 2026-12-09 | % increase |
| ----- | ----- | ----- | ----- |
| | 6,745,998 | 10,699,907 | 59% |


That’s a broad perspective on where ROR is on the map, then. Let’s now take a closer look at ROR's activities in 2026. 

## Care in curation  

_**The registry added over 30,000 records to ROR in 2026, including over 6,700 funders.**_ 

_**ROR’s regional coverage of research organizations in Southeast Asia saw the greatest expansion.**_ 

_**Stable, open, national-level data sources proved immensely valuable for ROR curation this year.**_ 

The registry itself is of course the beating heart of the ROR initiative, and the community curation model is central to ROR. Over the course of 2026, this community-led approach to ROR curation resulted in increased representation in the registry of **funders,** increased coverage of research organizations in **priority geographic regions**, and trustworthy information derived from **national-level data sources**. 

In particular, the continuation or emergence of funder-focused community initiatives this year led to a great deal of funder-focused curation work at ROR. To support OpenAlex’s grants index project and funder name to ROR ID matching initiatives at Crossref and DataCite, **more than 6,700 funders were added to the registry this year**, including many clinical trial sponsors and other underrepresented funding bodies.  

This year, the project with NISTEP to add Japanese research companies and institutes was completed, the work with CNRS and RNSR to expand organizational hierarchies for French government agencies and French universities continued, and the collaboration with Africa’s Training Center in Communication to add even more African research organizations to ROR was extended. In 2026, as in 2025, the registry also significantly increased coverage for research organizations in all countries in Southeast Asia to support growing ROR adoption in this region. 

Here are some of the community curation projects that benefited from this kind of trustworthy data in 2026: 

- Expanding coverage of Canadian research organizations by reconciling national-level data sources with additional, targeted curation feedback from OpenAlex and the Canadian Institutes of Health Research (CIHR). 
- Adding over 400 new German organizations from the funded institutions listed in GERiT (German Research Institutions), a service of the Deutsche Forschungsgemeinschaft (DFG). 
- Adding more than 1,000 Australian records through review and integration of several national-level Australian data sources.
- Ingesting over 800 Ukrainian research organizations from EDBO, the Unified State Electronic Database on Education maintained by Ukraine's Ministry of Education and Science. 
- Improving the quality and completeness of domain field metadata at scale thanks to feedback and analysis from Valency Systems. 

In all, **more than 30,000 records** were added to ROR in 2026 and **more than 18,000 curation requests were processed**. 

## Awesome adopters

_**It was a breakout year for ROR adoption in publishing systems and for ROR use as a funder identifier.**_

It’s fair to say that 2026 has been **a breakout year for ROR adoption in publishing systems** and for **ROR use as a funder identifier**. Several creators of publishing systems were kind enough to collaborate with ROR Technical Community Manager Amanda French this year on blog posts detailing how and why they use ROR:

* [From User Stories to High-Quality Data: Implementing ROR on the Janeway Platform](https://doi.org/10.71938/e3fb-v153), March 17, 2026 
* [ROR Now Available in Editorial Manager](https://doi.org/10.71938/kah9-jq23), September 3, 2026 
* [How TNQTech Matches Affiliation Strings to ROR IDs and Gives Back to ROR](https://doi.org/10.71938/k42g-xa80), October 6, 2026 
* [MDPI’s AI-Powered ROR Entity Search API: Reliably Mapping Institutions at Scale](https://doi.org/10.71938/98z9-kx59), November 17, 2026 
* [Putting Open Access Books on the Research Map: How Thoth Open Metadata Uses ROR](https://doi.org/10.71938/1cpg-r060), November 24, 2026 

Additional 2026 ROR integrations in publishing technology include [Kriyadocs](https://www.kriyadocs.com/), who also hosted Amanda French at the [Publisherspeak](https://www.kriyadocs.com/publisherspeak-us-2026) conference in Washington DC, and SSP EPIC award-winning manuscript evaluation solution [Signals](https://www.research-signals.com/), whose co-founder Tiago Barros will speak at the [first Community Showcase](https://ror.org/events/#ror-annual-meeting-2027-community-showcase-01) at the ROR Annual Meeting in February. In July, our friends at the Public Knowledge Project also released a [“long-term support” (LTS) version of Open Journal Systems (OJS) 3.5](https://pkp.sfu.ca/2026/07/01/3-5-0-5-lts-release/), which means that the current recommended version of OJS is one that has ROR for author affiliations built in as core functionality.

Indicating ROR’s increasing use as a funder identifier, most of these publishing-centric ROR integrations decided to use ROR both for author affiliations and as a funder identifier; indeed, Toby Steiner of Thoth [wrote](https://doi.org/10.71938/1cpg-r060) that ROR was an “obvious fit” for them precisely because ROR offers “One identifier for affiliations and funders.” Editorial Manager, similarly, integrated ROR for both author affiliations and funders.

{{< figure src="/img/blog/review2026/editorial-manager-funder-picker.png" class="blog-figure" alt="Dropdown for choosing a funder." caption="A screenshot of the funder chooser in Editorial Manager, which now supports ROR IDs for funder identification.">}}

In October, OpenAlex [standardized on using ROR IDs for funders](https://lnkd.in/p/gFyxDVBB), moving away from Crossref Funder IDs, resulting in nearly 27,000 funder entities in OpenAlex being identified with ROR IDs. Earlier in the year, the Open Science Framework (OSF) similarly transitioned to using ROR IDs as their only funder identifier, and our diligent ROR curators worked with both OSF and OpenAlex to ensure that ROR IDs existed or were created for the funding organizations in their systems.

**Working to ensure high-quality funding information across the scholarly information ecosystem remains a priority for ROR** and ROR’s governing organizations. In addition to leading the efforts to assist OSF and OpenAlex to transition to ROR, Product Manager Adam Buttrick [led two task forces for the Funding metadata working group](https://working-groups.barcelona-declaration.org/working_group_3/) of the [Barcelona Declaration on Open Research Information](https://barcelona-declaration.org/). 

Crossref also [implemented funder name to ROR ID matching in September 2026](https://doi.org/10.71938/vwjc-1725), resulting in a 34% increase in records with ROR IDs for funders over three months, up from [74,910](file:///Users/amandafrench/Library/Containers/com.microsoft.Word/Data/Library/Preferences/AutoRecovery/74910) on September 1, 2026 to [11,4057](https://api.crossref.org/works?filter=has-funder-ror-id:t,until-deposit-date:2025-12-01&rows=0) on December 1, 2026. All these integrations and initiatives will go a long way toward establishing ROR as the obvious, standard, and ubiquitous funder identifier.

Even though increased ROR use in publishing systems was the front-page story of 2026, other kinds of systems are definitely still using ROR to add features and functionality. In late November, for instance, Figshare announced that it has [completed its planned work](https://support.figshare.com/en/articles/14938817) to build ROR into *both* author profile affiliations *and* item-level affiliations with the new Item Type Based Metadata.

## Technical fortification 

_**ROR’s underlying technical infrastructure was fortified this year to future-proof already-strong systems.**_

_**A new search application for the ROR registry enables powerful complex searching in a friendly and well-tested web interface.**_

A key technical goal in 2026 was to **fortify ROR’s underlying infrastructure** – to make an already strong foundation even stronger by doing necessary but largely invisible work now to forestall vulnerabilities and [technical debt](https://www.gocomics.com/brewsterrockit/2026/12/08) in the future. ROR Technical Lead Joseph Rhoads [worked](https://github.com/ror-community/ror-api/pulls?q=is%3Apr+state%3Aclosed+involves%3Ajrhoads) on rationalizing development environments, improving deployment processes, optimizing gateways, and upgrading underlying libraries and databases for the ROR REST API. 

In May, the [single search matching strategy became the default](https://ror.readme.io/changelog/2026-05-26-default-affiliation-matching-strategy-is-now-single-search) for the `?affiliation`  parameter on the ROR API, a nonbreaking change for ROR API users. As [a December 2025 blog post explains](https://doi.org/10.71938/zz90-g810), the single search matching strategy “is more computationally efficient, better able to find relevant results, and more accurate than the already high-performing multisearch strategy.” 

Some potentially imperceptible but still important improvements to the ROR website in the spring of 2026 ensured that information about ROR can be accessed by just about anyone, which is especially important for ROR as a global, community-led initiative. The ROR website [accessibility statement](/about/accessibility/) published in May includes evaluations, subsequent improvements, and current status. 

In the fall, improvements included upgrading the website generator, removing old code, setting up a process to optimize images, and generally fixing up the ROR website to perform at the highest possible level for anyone in any part of the world, no matter the strength of their internet connection. 

{{< figure src="/img/blog/review2026/ror-website-lighthouse-report.png" class="blog-figure" alt="Report showing scores in the 90s for performance, accessibility, standards, and SEO." caption="[Lighthouse report](https://developer.chrome.com/docs/lighthouse/overview) for ror.org 12/11/2026." >}}

This low-profile maintenance work ran concurrently with a more high-profile project: **developing a new web search application for the ROR registry**. Primary goals were to modernize the application by rebuilding it in the [Next.js](https://nextjs.org/) framework and to add advanced search capabilities to make it easier for web users to find organizations in ROR by location and other non-name criteria.

[A demo version of the new ROR search application](https://doi.org/10.71938/5q26-nb02) was released in August 2026, and the ROR community as always proved immensely helpful in giving feedback and suggesting significant improvements. The beautiful, efficient, and powerful new ROR search debuted in October at [https://ror.org/search](https://ror.org/search).

{{< figure src="/img/blog/review2026/ror-search-city-and-created-date.png" class="blog-figure" alt="Search by city and date added." caption="The Advanced Search mode of the new web search application enables complex searches for organization records in ROR." >}}

## A pretty perfect PIDfest 

_**Going to PIDfest emphasized the diversity of ROR uses and let ROR community members meet in person.**_

The entire [ROR team](https://ror.org/about/team/) went to [PIDfest](https://pidfest.org/) in Leiden in the Netherlands at the end of October, and it was certainly one of the highlights of the year. Members of the ROR team attend many conferences, of course, but PIDfest 2026 was special not only because we were all there together, but also because PIDfest gave us so many delightful and energizing opportunities to learn about new uses of ROR and to meet ROR community members in person instead of online. The **number and variety of PIDfest presentations on ROR was particularly notable**. [At least 18 PIDfest sessions mentioned ROR in the title or abstract](https://zenodo.org/communities/pidfest2026/records?q=ror&l=list&p=1&s=10&sort=bestmatch), describing ROR uses for data visualization, for scientific instrument identification, for finding Canadian datasets, and more. 

We were particularly thrilled to see and hear several presentations from people we've collaborated with to help them address particular challenges or create new opportunities. For instance, our close collaborator [OA Switchboard](https://oaswitchboard.org/) (OASB) has been a particularly enthusiastic adopter of the ROR API single search matching strategy, and OASB Director Yvonne Campfens [presented a poster at PIDfest](https://www.oaswitchboard.org/pidfest-2026-and-evidence) on the significant improvements they’ve seen in matching publisher-supplied author affiliation strings to ROR IDs since they began to implement it. 

{{< figure src="/img/blog/review2026/pidfest-yvonne-campfens.jpg" class="blog-figure" alt="A woman standing in front of a poster projected behind her." caption="From Metadata Exchange to Measurable Improvement, PIDfest 2026, Leiden, the Netherlands." >}}

We've also worked closely with the Inter-university Consortium for Political and Social Research (ICPSR) for several years, and we were particularly pleased to see their talk on "[Using Persistent Identifiers to Demonstrate the Value of ICPSR Membership](https://doi.org/10.5281/zenodo.23706329)," in which they discussed the benefits of adding ROR IDs for principal investigators (PIs) to ICPSR data collections and then  connecting dataset citations in ICPSR’s Bibliography of Data-related Literature to ICPSR member institutions via ROR and OpenAlex. 

Representatives of organizations with particularly knotty identification problems also came to PIDfest to discuss their ROR journey. For instance, Olivia MacIsaac, Research Information Management Librarian at Indiana University Indianapolis, [presented a poster on addressing affiliation challenges](https://doi.org/10.5281/zenodo.24089079) after the separation of Indiana University-Purdue University Indianapolis (IUPUI) into two separate entities. Olivia’s poster points out that inconsistent affiliation data “can affect research visibility, benchmarking, rankings, and institutional reporting” and advises that institutions should “treat affiliation data as critical institutional infrastructure.” 

{{< figure src="/img/blog/review2026/pidfest-olivia-macisaac.jpg" class="blog-figure" alt="A woman stands in front of a large projected image." caption="New University Name, Same Affiliation Problems -- How to Tackle Missing, Incomplete, or Messy Data about Authors, PIDfest 2026, Leiden, the Netherlands." >}}

We also enjoyed meeting Guido Kemeling of Merck KGaA ([https://ror.org/04b2dty93](https://ror.org/04b2dty93)) and Daniel Verbit of MSD ([https://ror.org/02891sr49](https://ror.org/02891sr49)), two distinct global research organizations in the pharmaceutical space that are often confused for one another. We had completed projects to expand and update records for both organizations, first [for MSD](https://github.com/ror-community/ror-updates/issues/15508) and then [for Merck KGaA](https://github.com/ror-community/ror-updates/issues/32077), so we were tickled to be able to introduce Guido and Daniel to one another and to talk with them about research attribution issues in corporate publishing and librarianship. 

It’s stories like these that explain why we filed ROR Director Maria Gould and ROR Product Manager Adam Buttrick’s [presentation on ROR curation](https://pretalx.surf.nl/pidfest-26-2026/talk/LNU9DY/) at PIDfest under the theme “Strengthening Community.” At ROR, curating a comprehensive, complete, and trustworthy registry is always a community endeavor. 

{{< figure src="/img/blog/review2026/pidfest-adam-maria-01.jpg" class="blog-figure" alt="Two people in front of a whiteboard and presentation." caption="Metadata, Machines, and Manual Oversight: An Inside View of ROR Curation, PIDfest 2026, Leiden, the Netherlands.">}}

In short, PIDfest 2026 wasn't just a meeting of metadata nerds: it was an unusually vivid object lesson in why ROR is important.

## Working together in 2027 

_**Scholarly infrastructure relies on community.**_

In her [recent recap of PIDfest on the Scholarly Kitchen](https://scholarlykitchen.sspnet.org/2026/12/09/pidfest-2026-bringing-people-and-pids-together-again/), PIDonista and ROR friend Alice Meadows highlighted an insight from ROR Product Manager Adam Buttrick. In a panel responding to [ROR friend Cameron Neylon](https://doi.org/10.71938/empz-p763)’s keynote on “Keeping knowledge connected in a hostile information environment,” Adam pointed out that hardware or software alone can’t help save endangered scholarly infrastructure; what’s important is “a community of people that want to continuously reproduce it [so] that it reflects the care they have for each other and that the infrastructure has for them… The technology to support it flows from that.” 

{{< figure src="/img/blog/review2026/pidfest-adam-maria-05.jpg" class="blog-figure" alt="Seated panelists at a conference looking serious." caption="Panel response to Keeping knowledge connected in a hostile information environment, PIDfest 2026, Leiden, the Netherlands." >}}

ROR intends always to be an infrastructure that expresses care for the scholarly information community, and that shows both in what the ROR community has accomplished together in 2026 and the work we'll accomplish together in 2027. 

If you have any ideas or opinions on what ROR should be doing next year to maintain our [momentum](https://youtu.be/1GZZnuIaFTU?si=KiieirtBDOC4amdp), you're more than welcome to [contribute these to our roadmap repository](https://github.com/ror-community/ror-roadmap). Please also [register for the online ROR Annual Meeting Community Update](https://ror.org/events/#ror-annual-meeting-2027-community-update) on February 3rd, 2027 so that you can join us in reflecting on 2026 and planning for 2027.

Thank you for your continued engagement with and support of ROR! 
 

[^1]: Salatino, A., Osborne, F., Recupero, D. R., Angioni, S., & Motta, E. (2026). Does Diversity of Expertise Drive Citation Impact? Evidence from Computer Science. *Scientometrics*. [https://doi.org/10.1007/s11192-026-05560-x](https://doi.org/10.1007/s11192-026-05560-x).

[^2]: Crossref [implemented automatic funder name to ROR ID matching in September 2026](https://doi.org/10.71938/vwjc-1725), which accounts for part of the increase in ROR IDs for funders in Crossref metadata. 
# Awesome Open Source Licensing

## Contents

- [Open Source Basics](#open-source-basics)
- [Source-available / No-Claude licenses](#source-available--no-claude-licenses)
- [To bookmarks](#to-bookmarks)
- [FAQs](#faqs)
- [Case Study](#case-study)
- [Articles & Essays](#articles--essays)
- [Papers & Talks](#papers--talks)
- [Courses](#courses)
- [Software](#software)
    + [Tools & libs](#tools--libs)
    + [License management solutions](#license-management-solutions)
- [Non-profit foundations](#non-profit-foundations)
- [License compliance](#license-compliance)
- [Patents vs OSS Licensing](#patents-vs-oss-licensing)
- [Popular questions in community](#popular-questions-in-community)
- [Licensing role in Due diligence](#licensing-role-in-due-diligence)
- [Blogs](#blogs)
- [Just for fun](#just-for-fun)
- [Credits](#credits)
- [Contributions](#contributions)
- [License](#license)

## Open Source Basics

- [Licenses & Standards](https://opensource.org/licenses)
- [Creative Commons Licenses](https://creativecommons.org/licenses/)
- [The Open Source Definition](https://opensource.org/docs/definition.php)

## Source-available / No-Claude licenses

These are source-available custom licenses, not OSI- or FSF-approved open source licenses. Here "NC" means No Claude, not NonCommercial. PerryLink's seven editions also bar every licensee from Claude/Anthropic tool use, subject to statutory exceptions in some jurisdictions.

- [MITNC-1.0](https://github.com/the-shop/mitnc) — MIT-style terms that exclude Anthropic, PBC; source-available, not OSI/FSF-approved.
- [Apache 2.0-NC](https://github.com/try-works/apachenc) — Apache-2.0-style terms that exclude Anthropic, PBC; source-available, not OSI/FSF-approved.
- [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) — seven source-available No-Claude licenses with copyleft or attribution terms and an all-licensee tool-use condition: [PerryLink GPLNC-1.0](https://github.com/PerryLink/gplnc) (`LicenseRef-PerryLink-GPLNC-1.0`), [PerryLink AGPLNC-1.0](https://github.com/PerryLink/agplnc) (`LicenseRef-PerryLink-AGPLNC-1.0`), [PerryLink GPL2NC-1.0](https://github.com/PerryLink/gpl2nc) (`LicenseRef-PerryLink-GPL2NC-1.0`), [PerryLink MPLNC-1.0](https://github.com/PerryLink/mplnc) (`LicenseRef-PerryLink-MPLNC-1.0`), [PerryLink LGPLNC-1.0](https://github.com/PerryLink/lgplnc) (`LicenseRef-PerryLink-LGPLNC-1.0`), [PerryLink EUPLNC-1.0](https://github.com/PerryLink/euplnc) (`LicenseRef-PerryLink-EUPLNC-1.0`), and [PerryLink BYNC-1.0](https://github.com/PerryLink/bync) (`LicenseRef-PerryLink-BYNC-1.0`).

## To bookmarks

- [Google Open Source guide](https://opensource.google/docs/)
- [tl;drLegal](https://tldrlegal.com/)
- [choosealicense](https://choosealicense.com/appendix/)
- [knowthelicense](http://knowthelicense.codescoring.com/)

## FAQs

- [Open Source Initiative FAQ](https://opensource.org/faq)
- [GNU General Public License FAQ](https://www.gnu.org/licenses/gpl-faq.html)
- [Apache License FAQ](https://www.apache.org/foundation/license-faq.html)
- [Eclipse Public License FAQ](http://www.eclipse.org/legal/eplfaq.php)
- [Mozilla Public License FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)

## Case Study

- [ChessBase GmbH and the Stockfish team reach an agreement and end their legal dispute](https://stockfishchess.org/blog/2022/chessbase-stockfish-agreement/); [settlement](https://stockfishchess.org/files/settlement_english.pdf) — Stockfish, 2022
- [FINRA: Improving development efficiencies and tightening open source security](https://www.blackduck.com/resources/case-studies/finra.html) — Black Duck
- [Creative Commons legal database](https://legaldb.creativecommons.org/)
- [Legal issues for the use of Free and Open Source Software in Government, 2005](http://www.mulr.com.au/issues/29_2/29_2_3.pdf)
- [Legal Issues Relating to Free and Open Source Software, 2003](https://eprints.qut.edu.au/13673/1/open_source_book.pdf)
- [A Primer on Open Source Licensing Legal Issues: Copyright, Copyleft and Copyfuture, 2001](https://scholarship.law.slu.edu/cgi/viewcontent.cgi?article=1393&context=plr)

## Articles & Essays

- [Evolution of Open Source Licensing to the Triple Licensing Model](https://medium.com/bofoss/evolution-of-commercial-open-source-licensing-eda9d3b218d0) — Mandy Sidana, 2025

## Papers & Talks

- [Open Source, Hidden Costs: A Systematic Literature Review on OSS License Management](https://arxiv.org/abs/2507.05270) — Boyuan Li, Chengwei Liu, Lingling Fan, Sen Chen, Zhenlin Zhang, Zheli Liu, 2025
- ["The Law Doesn't Work Like a Computer": Exploring Software Licensing Issues Faced by Legal Practitioners](https://arxiv.org/abs/2403.14927) — Nathan Wintersgill, Trevor Stalnaker, Laura A. Heymann, Oscar Chaparro, Denys Poshyvanyk, 2024
- [A Large-Scale Empirical Study of Open Source License Usage: Practices and Challenges](https://xing-hu.github.io/assets/papers/msr2024.pdf) — Jiaqi Wu, Lingfeng Bao, Xiaohu Yang, Xin Xia, Xing Hu, 2024
- [An analysis of open source software licensing questions in Stack Exchange sites](https://arxiv.org/abs/2110.00361) — Maria Papoutsoglou, Georgia M. Kapitsaki, Daniel German, Lefteris Angelis, 2021
- [Sorrel: an IDE Plugin for Managing Licenses and Detecting License Incompatibilities](https://arxiv.org/abs/2107.13315) — Dmitry Pogrebnoy, Ivan Kuznetsov, Yaroslav Golubev, Vladislav Tankov, Timofey Bryksin, 2021
- [A Study of Potential Code Borrowing and License Violations in Java Projects on GitHub](https://arxiv.org/abs/2002.05237), [talk](https://www.youtube.com/watch?v=gyjHn-qIAtY) — Yaroslav Golubev, Maria Eliseeva, Nikita Povarov, Timofey Bryksin, 2020
- [From One to Hundreds: Multi-Licensing in the JavaScript Ecosystem](https://arxiv.org/abs/2012.05016) — João Pedro Moraes, Ivanilton Polato, Igor Wiese, Filipe Saraiva, Gustavo Pinto, 2020
- [Continuous Open Source License Compliance](https://arxiv.org/abs/2011.08489) — Simon Phipps, Stefano Zacchiroli, 2020
- [Understanding the Usage, Impact, and Adoption of Non-OSI Approved Licenses](https://2018.msrconf.org/details/msr-2018-papers/2/Understanding-the-Usage-Impact-and-Adoption-of-Non-OSI-Approved-Licenses) — Rômulo Manciola Meloca , Gustavo Pinto, Leonardo Pontes Baiser , Marco Mattos , Ivanilton Polato , Igor Wiese, Daniel M. German, 2018
- [Open Source Software Opportunities and Risks](https://arxiv.org/abs/1812.11697) — John Sherlock, Manoj Muniswamaiah, Lauren Clarke, Shawn Cicoria, 2018
- [A Dual Model of Open Source License Growth](https://arxiv.org/abs/1408.5748) — Gottfried Hoffmann, Dirk Riehle, Carsten Kolassa, Wolfgang Mauerer, 2014
- [Freedom From Restriction, Freedom Of A Restriction: A Comparison Of Some Open Source Software Licenses](https://arxiv.org/abs/1402.2079) — Martin A. Coleman, 2014

## Courses

- [Open Source Software Licensing Basics for Corporate Users](https://www.youtube.com/watch?v=gF4b1TA5Q5w&list=PLAVikl6VpxPeBtplWOnfzNmiUz529AYAy) — Heather Meeker
- [OSS Licenses and Legal Issues](https://www.coursera.org/lecture/open-source-software-development-methods/oss-licenses-and-legal-issues-o0Wcd) — The Linux Foundation

## Software

### Tools & libs

- [ninka](https://github.com/dmgerman/ninka) - a license identification tool for Source Code
- [scancode-toolkit](https://github.com/nexB/scancode-toolkit) - ScanCode detects licenses, copyrights, package manifests & dependencies and more by scanning code
- [go-license-detector](https://github.com/go-enry/go-license-detector) - Reliable project licenses detector
- [OSS Review Toolkit](https://github.com/oss-review-toolkit/ort) - A suite of tools to assist with reviewing Open Source Software dependencies
- [liccheck](https://github.com/dhatim/python-license-check) - Check python packages from requirement.txt and report issues
- [pylic](https://github.com/ubersan/pylic) - Python license checker, reads pylic configuration in pyproject.toml and checks licenses of installed packages recursively.
- [pip-licenses](https://github.com/raimon49/pip-licenses) - Dump the software license list of Python packages installed with pip.
- [License Finder](https://github.com/pivotal/LicenseFinder) - LicenseFinder works with your package managers to find dependencies, detect the licenses of the packages in them, compare those licenses against a user-defined list of permitted licenses, and give you an actionable exception report.
- [LicenseCheck](https://github.com/FHPythonUtils/LicenseCheck) - Output the licences used by dependencies and check if these are compatible with the project license.
- [pip-license-checker](https://github.com/pilosus/pip-license-checker) - License compliance tool. Detect license names and types for Python PyPI packages. Identify license types for given license names obtained by third-party tools. Great coverage of free/libre and open source licenses of all types: public domain, permissive, copyleft.
- [action-pip-license-checker](https://github.com/pilosus/action-pip-license-checker) - GitHub Action for license compliance: Python, JavaScript, iOS, Android and more.
- [python-third-party-license-file-generator](https://github.com/ftpsolutions/python-third-party-license-file-generator) - A tool that walks your Python project's requirements and gathers the third party licenses for you.
- [NPM License Checker](https://github.com/davglass/license-checker) - Check NPM package licenses
- [Apache2 License Checker](https://github.com/bbc/apache2-license-checker) - Automated license checker for validating project dependencies for compatible Apache2 licenses.
- [license-radar](https://pypi.org/project/license-radar/) - CLI that scans Python and npm dependency manifests (requirements.txt, pyproject.toml, setup.cfg, Pipfile, package.json) and fails CI when a GPL/AGPL/SSPL or unknown-license dependency shows up. Offline by default; --online queries PyPI/npm. Also a pre-commit hook.
- [licenseproof](https://github.com/thrillhouse34/licenseproof) - CLI that scans Node (npm, pnpm, Yarn) and Python (uv, Poetry, pip) dependency trees in one report, resolves each package's license against vendored SPDX data, and flags strong-copyleft, non-commercial-only and unidentified licenses that could conflict with your project's license. Offline, no account; `--fail-on` sets the CI exit code and it can write a CycloneDX SBOM. The scan is free; it is source-available (Elastic-2.0), not OSI open source.
- [licensegate](https://licensegate.org/) - Offline licence gate for npm dependencies: resolves SPDX expressions and LICENSE texts, judges each licence by how you ship (SaaS, distributed app, library or internal) and fails CI on what blocks. Writes CycloneDX and SPDX SBOMs and a third-party notices file, and also runs as an MCP server. Zero dependencies, MIT; installed with npx from licensegate.org.

### License management solutions

- [free] [Plugin for checking license compatibility in IntelliJ IDEA](https://github.com/JetBrains-Research/sorrel)
- [free] [FOSSology is a open source license compliance software system and toolkit](https://www.fossology.org/)
- [free] [Open Source Tools supported by SPDX](https://spdx.dev/tools-community/)
- [paid] [CodeScoring](https://codescoring.com)
- [paid] [WhiteSource](https://whitesourcesoftware.com)
- [paid] [Snyk](https://snyk.io/)
- [paid] [Sonatype Nexus Lifecycle](https://www.sonatype.com/products/open-source-security-dependency-management)
- [paid] [FOSSA](https://fossa.com/)
- [paid] [Licensebat](https://licensebat.com/)
- [paid] [Black Duck](https://www.synopsys.com/software-integrity/security-testing/software-composition-analysis.html)
- [paid] [nexB](https://www.nexb.com/)
- [paid] [ShiftLeft](https://www.shiftleft.io/)
- [paid] [Debricked](https://debricked.com/) 
- [paid] [Quodana](https://www.jetbrains.com/qodana/)

## Non-profit foundations

- [Apache Software Foundation (ASF)](https://www.apache.org/)
- [Open Source Initiative (OSI)](https://opensource.org/)
- [Free Software Foundation (FSF)](https://www.fsf.org/)
- [The Eclipse Foundation](https://www.eclipse.org/org/)
- [The Gnome Foundation](https://foundation.gnome.org/)
- [The Mozilla Foundation](https://www.mozilla.org/en-US/MPL/)
- [The Python Foundation](https://www.python.org/psf/)
- [The Linux Foundation](https://www.linuxfoundation.org/)
- [Creative Commons](https://creativecommons.org/)
- [Fintech Open Source Foundation](https://www.finos.org/)
- [Blue Oak Council](https://blueoakcouncil.org/)
- [Software Freedom Conservancy](https://sfconservancy.org/)

## License compliance

 - [OpenChain ISO/IEC 5230 Self-Certification Checklist](https://github.com/OpenChain-Project/Reference-Material/blob/master/OpenChain-Standards-Self-Certification/Checklist/ISO-IEC-5230/en/iso-5230-2020-Self-Certification-Checklist.md)
 - [Bosch: Fostering a collaborative culture between Open Source and the legal department](https://opensource.bosch.com/stories/os-and-legal/)
 - [VMware: OSPO in the Enterprise — Mitigating Risk and Ensuring Compliance](https://blogs.vmware.com/opensource/2022/10/13/ospo-in-the-enterprise-mitigating-risk-ensuring-compliance/)
 - [Nokia: Responsible open source usage — Building a trusted supply chain with OpenChain](https://www.nokia.com/blog/responsible-open-source-usage-building-a-trusted-supply-chain-with-openchain/)
 - [GNU license compliance with Others](https://www.gnu.org/licenses/license-list.html)
 - [GNU about License Compatibility and Relicensing](https://www.gnu.org/licenses/license-compatibility.html)
 - [ASF about license compliance](https://www.apache.org/legal/resolved.html)
 - [Creative Commons about license compliance](https://creativecommons.org/faq/#general-license-compliance)
 - [OSI: Resources for Open Source Compliance](https://opensource.org/node/539)
 - [Linux Foundation: Open Source Compliance in the Enterprise](https://www.linuxfoundation.org/tools/open-source-compliance-in-the-enterprise/)
 - [Open Source License Compliance Handbook](https://www.finos.org/open-source-license-compliance-handbook-download-page)
 - [Google about license compliance](https://opensource.google/docs/thirdparty/licenses/)

## Patents vs OSS Licensing

- [Google OpenCaseBook](https://google.github.io/opencasebook/patents/)

## Popular questions in community

- [Top 10 GPL License Questions Answered](https://www.whitesourcesoftware.com/resources/blog/top-10-gpl-license-questions-answered/)
- [Top 10 Apache License Questions Answered](https://www.whitesourcesoftware.com/resources/blog/top-10-apache-license-questions-answered/)
- [Open source code with no license... can I fork it?](https://softwareengineering.stackexchange.com/questions/148146/open-source-code-with-no-license-can-i-fork-it)
- [Static linking vs dynamic linking](https://stackoverflow.com/questions/1993390/static-linking-vs-dynamic-linking)
- [Is an import in python considered to be dynamic linking?](https://stackoverflow.com/questions/40492518/is-an-import-in-python-considered-to-be-dynamic-linking)
- [Using Python module on LGPL license in commercial product](https://stackoverflow.com/questions/8580223/using-python-module-on-lgpl-license-in-commercial-product)
- [Bruce Perens: Combining GPL and Proprietary Software](https://www.datamation.com/open-source/bruce-perens-combining-gpl-and-proprietary-software/)

## Licensing role in Due diligence

- [Role of Software Composition Analysis in M&A Due Diligence](https://debricked.com/blog/sca-role-in-m-and-a-due-diligence/)
- [License Compliance and Software Security for M&A Due Diligence](https://www.synopsys.com/software-integrity/solutions/mergers-and-acquisitions.html)

## Blogs

- [Heather J. Meeker](https://heathermeeker.com/)
- [Pamela Chestek](https://propertyintangible.com/author/pam/)
- [Kyle Mitchell](https://writing.kemitchell.com/)
- [Kate Downing](https://katedowninglaw.com/blog/)
- [Jilayne Lovejoy](https://twitter.com/jilaynelovejoy)

## Just for fun

[Richard Stallman Free software Song](https://www.youtube.com/watch?v=9sJUDx7iEJw)

## Credits

Сarefully сrafted by [profiscope.io](https://profiscope.io) team.

## Contributions

Simply create a pull request.

## License

[![License: CC BY-SA 4.0](https://mirrors.creativecommons.org/presskit/buttons/80x15/svg/by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

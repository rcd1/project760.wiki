[if you just want to see the rankings.](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#all-the-scores-ranked)    
1. Identify Weaknesses
- Select 5 weaknesses from either the IEEE Top 10 or the STRIDE analysis of your system.
[Going to use my STRIDE Analysis!](https://github.com/user-attachments/files/35839470/Part2_STRIDE.htm)

| STRIDE ID | Weakness |
| --- | --- |
| 4 | [Weak Audit Data Protection](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#4-weak-audit-data-protection) |
| 5 | [Weak Credential Storage](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#5-weak-credential-storage) |
| 6 | [Excessive Resource Consumption](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#6-excessive-resource-consumption) |
| 9 | [Weak Resource Access Control](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#9-weak-resource-access-control) |
| 10 | [Remote Code Execution](https://github.com/rcd1/project760/wiki/Part-4:-Secure-Programming#10-remote-code-execution) |

2. Calculate CWSS Score
- For each weakness, calculate a CWSS score.
- Consider Base Finding, Attack Surface, and Environmental factors.
- Use the following link to get the full formulas and examples: [the link](https://cwe.mitre.org/cwss/cwss_v1.0.1.html)
### #4: Weak Audit Data Protection
#### Total: 16.4 / 100
#### Base Finding: 72 / 100
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| TI | Medium (M) | 0.6 | Audit record integrity would be compromised, but other operations could continue. |
| AP | Partially Privileged | 0.9 | The attacker would gain unauthorized privileges to modify protected audit records. |
| AL | Application (A) | 1.0 | The acquired privileges are within the application. |
| IC | None (N) | 1.0 | Assume ownership verification is absent. |
| FC | Unknown (UK) | 0.5 | Weakness has not been verified as present yet. |
#### Attack Surface 0.83 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| RP | Regular User (RU) | 0.7 | Assume an authenticated patron can reach the vulnerability. |
| RL | Application (A) | 1.0 | Requires an application account. |
| AV | Internet | 1.0 | Accessible through the web application. |
| AS | Moderate | 0.8 | Assume ordinary password-based authentication. |
| IN | None (N) | 1.0 | No other user is needed. |
| SC | Unknown (UK) | 0.5 | Haven't established which configurations contain the weakness. |
#### Environmental 0.275 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| BI | Medium | 0.6 | Compromises accountability and incident investigation without necessarily interrupting library operations. |
| DI | Unknown (UK) | 0.5 | No implementation to evaluate discoverability. |
| EX | Unknown (UK) | 0.5 | No implementation weakness to evaluate. |
| EC | Unknown (UK) | 0.5 | External control hasn't been considered fully. |
| P | Unknown (UK) | 0.5 | Haven't assessed the prevalence of the weakness yet. |
***
### #5: Weak Credential Storage
#### Total: 22.2 / 100
#### Base Finding: 84 / 100
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| TI | High (H) | 0.9 | Compromised passwords could expose protected accounts and patron information. |
| AP | Partially Privileged (P) | 0.9 | Assume the attacker recovers a librarian's password and can impersonate that librarian. |
| AL | Application (A) | 1.0 | Privileges can be acquired within the application. |
| IC | None (N) | 1.0 | Assume ownership verification is absent. |
| FC | Unknown (UK) | 0.5 | It is not known how educated our librarians are in keeping their credentials safe. |
#### Attack Surface 0.755 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| RP | Partially Privileged (P) | 0.6 | Requires access to stored credential records. |
| RL | Application (A) | 1.0 | Assume database-level read privileges rather than OS access. |
| AV | Intranet (R) | 0.8 | Assume the credential storage is reached through the internal data tier. |
| AS | Unknown (UK) | 0.5 | Database authentication details are not specified. |
| IN | None (N) | 1.0 | Password recovery does not require another user. |
| SC | Unknown (UK) | 0.5 | Haven't established which configurations contain the weakness. |
#### Environmental 0.35 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| BI | High (H) | 0.9 | Compromised accounts undermine authentication and patron confidentiality. |
| DI | Unknown (UK) | 0.5 | Credential storage implementation isn't specified. |
| EX | Unknown (UK) | 0.5 | Password strength or hashing implementation aren't specified |
| EC | Unknown (UK) | 0.5 | External control hasn't been specified |
| P | Unknown (UK) | 0.5 | Haven't assessed the prevalence of the weakness yet. |
***
### #6: Excessive Resource Consumption:
#### Total: 21.4 / 100
#### Base Finding:  68/ 100
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| TI | High (H) | 0.9 | Resource exhaustion could disrupt multiple library operations. |
| AP | None (N) | 0.1 | The attacker gains no additional privileges. |
| AL | Application (A) | 1.0 | The application is the affected layer. |
| IC | None (N) | 1.0 | Assume effective resource consumption limits are absent. |
| FC | Unknown (UK) | 0.5 | Weakness has not been verified as present yet. |
#### Attack Surface 0.9 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| RP | None (N) | 1.0 | Public catalog access requires no privileges. |
| RL | Application (A) | 1.0 | Requests target application functionality. |
| AV | Internet | 1.0 | The public OPAC is accessible remotely. |
| AS | None | 1.0 | Public search does not require authentication. |
| IN | None (N) | 1.0 | No other user is needed. |
| SC | Unknown (UK) | 0.5 | Haven't established which configurations contain the weakness. |
#### Environmental 0.35 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| BI | High (H) | 0.9 | Unavailability culd prevent catalog searches, checkouts, and returns. |
| DI | Unknown (UK) | 0.5 | Resource limitations have not been tested. |
| EX | Unknown (UK) | 0.5 | Actual server capacity and request costs are unspecified. |
| EC | Unknown (UK) | 0.5 | External rate limiting and system protections hasn't been specified. |
| P | Unknown (UK) | 0.5 | Haven't assessed the prevalence of the weakness yet. |
***
### #9: Weak Resource Access Control:
#### Total: 23.2 / 100
#### Base Finding: 80 / 100
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| TI | High (H) | 0.9 | Confidential patron records could be exposed. |
| AP | Regular User (RU) | 0.7 | Can gain access to another user's protected information. |
| AL | Application (A) | 1.0 | Privileges can be acquired within the application. |
| IC | None (N) | 1.0 | Assume ownership verification is absent. |
| FC | Unknown (UK) | 0.5 | Weakness has not been verified as present yet. |
#### Attack Surface 0.83 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| RP | Regular User (RU) | 0.7 | Requires an existing patron account. |
| RL | Application (A) | 1.0 | Requires privileges in the application. |
| AV | Internet | 1.0 | Accessible through the patron web interface. |
| AS | Moderate | 0.8 | Assume ordinary password-based patron authentication. |
| IN | None (N) | 1.0 | No other user is needed. |
| SC | Unknown (UK) | 0.5 | Haven't established which configurations contain the weakness. |
#### Environmental 0.35 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| BI | High (H) | 0.9 | Violates patron privacy and library's confidentiality requirement. |
| DI | Unknown (UK) | 0.5 | No implementation to evaluate discoverability. |
| EX | Unknown (UK) | 0.5 | No implementation weakness to evaluate. |
| EC | Unknown (UK) | 0.5 | External control hasn't been considered fully. |
| P | Unknown (UK) | 0.5 | Haven't assessed the prevalence of the weakness yet. |
***
### #10: Remote Code Execution:
#### Total: 32.3 / 100
#### Base Finding: 86 / 100
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| TI | Critical (C) | 1.0 | Could gain control over the application. |
| AP | Partially Privileged (P) | 0.9 | Gains the privileges of the application service account. |
| AL | System (S) | 0.9 | Executes the code at the host operating system layer. (No containers ;-;) |
| IC | None (N) | 1.0 | Assume no effective internal mitigation present. |
| FC | Unknown (UK) | 0.5 | Hasn't been implemented yet... |
#### Attack Surface 1 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| RP | None (N) | 1.0 | Public catalog requires no account. |
| RL | Application (A) | 1.0 | The vulnerable functionality is part of the application. |
| AV | Internet | 1.0 | The application is accessible through a browser |
| AS | None (N) | 1.0 | Assumed the vulnerable operation is public. |
| IN | None (N) | 1.0 | No other user is needed |
| SC | Unknown (UK) | 0.5 | Haven't established which configurations contain the weakness. |
#### Environmental 0.375 / 1
| Metric | Value | Weight | Reasoning |
| --- | --- | --- | --- |
| BI | Critical (C) | 1.0 | Could interrupt the library's core operations! |
| DI | Unknown (UK) | 0.5 | No implementation to evaluate discoverability. |
| EX | Unknown (UK) | 0.5 | No implementation weakness to evaluate. |
| EC | Unknown (UK) | 0.5 | External control hasn't been considered fully. |
| P | Unknown (UK) | 0.5 | Haven't assessed the prevalence of the weakness yet. |
3. Rank Weaknesses
- Order your weaknesses by CWSS score (highest risk first).

- Present in a table: Weakness | CWSS Score | Mitigation
4. Reflection
- Compare your CWSS ranking with your initial intuition.
> What I had thought before calculating their CWSS scores:    

| Rank | Weakness | Reasoning |
| --- | --- | --- |
| 1 | Remote Code Execution | Most potential to compromise the entire application! |
| 2 | Weak Credential Storage | The authentication mechanism would be meaningless! |
| 3 | Weak Resource Access Control | The patron's sensitive info needs to be safe! |
| 4 | Excessive resource consumption | Library services could be made unavailable. Not good 👎 |
| 5 | Weak Audit Data Protection | Accountability and Incident Investigation relies on this not being tampered with. |


- Explain whether CWSS changed your prioritization.
#### All the Scores Ranked
| New Rank | Weakness | CWSS Score |
| --- | --- | --- |
| 1 | Remote Code Execution | 32.3 |
| 2 | Weak Resource Access Control | 23.2 |
| 3 | Weak Credential Storage | 22.2 |
| 4 | Excessive Resource Consumption | 21.4 |
| 5 | Weak Audit Data Protection | 16.4 |

> I had assumed the greater concern would've been that the credentials weren't secure because they could then impersonate librarians or access protected patron accounts, but it seems the greater issue is that those are even possible. So yes, it would be better to strengthen access control so that a compromised set of credentials won't be the end. Because the human element is so unknown... before MFA is implemented, it could be trivial to phish a librarian's password!   

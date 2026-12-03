1. Identify Weaknesses
- Select 5 weaknesses from either the IEEE Top 10 or the STRIDE analysis of your system.
[Going to use my STRIDE Analysis!](https://github.com/user-attachments/files/35839470/Part2_STRIDE.htm)

| STRIDE ID | Weakness |
| --- | --- |
| 4 | Weak Audit Data Protection |
| 5 | Weak Credential Storage |
| 6 | Excessive Resource Consumption |
| 9 | Weak Resource Access Control |
| 10 | Remote Code Execution |

2. Calculate CWSS Score
- For each weakness, calculate a CWSS score.
- Consider Base Finding, Attack Surface, and Environmental factors.
- Use the following link to get the full formulas and examples: https://cwe.mitre.org/cwss/cwss_v1.0.1.html
3. Rank Weaknesses
- Order your weaknesses by CWSS score (highest risk first).

- Present in a table: Weakness | CWSS Score | Mitigation
4. Reflection
- Compare your CWSS ranking with your initial intuition.
> What I had thought before calculating their CWSS scores:    

| Rank | Weakness | Reasoning |
| --- | --- | --- |
| 1 | Remote Code Execution | Most potential to compromise the entire application! |
| 2 | Weak Resource Access Control | The patron's sensitive info needs to be safe! |
| 3 | Weak Credential Storage | The authentication mechanism would be meaningless! |
| 4 | Excessive resource consumption | Library services could be made unavailable. Not good 👎 |
| 5 | Weak Audit Data Protection | Accountability and Incident Investigation relies on this not being tampered with. |


- Explain whether CWSS changed your prioritization.

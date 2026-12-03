In this section, you will identify potential threats to your chosen
system by applying multiple threat modeling techniques. The goal is to
explore how attackers might compromise your system, and how defensive
measures could mitigate these threats.

Step 1. Attack Tree (AT)
***
- Construct a plain attack tree showing how an attacker could achieve
one of their main goals (e.g., "Gain unauthorized access to system data").
Requirements for your tree:
- Use "difficult" and "trivial" as leaf node values
(to represent effort or feasibility).
- Include at least three "AND" nodes in your tree.
- The tree should show branching logic (AND/OR) for combining attacks.
- Present the attack tree diagram clearly using the tool:
http://satoss.uni.lu/members/piotr/adtool/
<img width="1960" height="448" alt="RD_AT_P2" src="https://github.com/user-attachments/assets/ebeb44bd-e597-445e-89f1-bf8549ea6951" />

Step 2. Attack-Defense Tree (ADT)
***
- Transform your attack tree into an Attack-Defense Tree (ADT).
- Use the ADTool software (requires Java; download from):
http://satoss.uni.lu/members/piotr/adtool/
Requirements for your ADT:
- Include at least 4 defensive measures
- Include at least 2 counter-attacks on defenses
- Show the defenses as countermeasures linked to
the attack nodes in your tree.
- Write the propositional logic formula that corresponds
to the Attack-Defense Tree.
<img width="1400" height="450" alt="RD_ADT_P2" src="https://github.com/user-attachments/assets/2e8be5a0-3f5b-42ee-989c-6278bc8f9c25" />

Propositional Formula:

| Symbol | Node |
| --- | --- |
 L1, L2 | Obtain library credentials; successfully authenticate
 P1, P2 | Reach patron-record operation; exploit missing authorization
 D1, D2 | Obtain database access; retrieve protected records
 M | Multifactor authentication
 O | Server-side ownership verification
 R | Database access restrictions
 E | Encryption of patron data
 S | Compromise authenticated session
 K | Compromise encryption key 

**Path 1: The Libarian Account**  
    $$L = L1 \land (L2 \land \lnot(M \land \lnot S))$$  
**Path 2: The Patron Account**  
    $$P = P1 \land (P2 \land \lnot O)$$  
**Path 3: The Database**  
    $$D = (D1 \land \lnot R) \land (D2 \land \lnot (E \land \lnot K))$$  
**From the Root**  
    $$G = L \lor P \lor D$$     
Step 3. Data Flow Diagram (DFD) and STRIDE
***
- Create a Data Flow Diagram (DFD) in Microsoft Threat Modeling Tool.
<img width="1220" height="560" alt="RD_DFD" src="https://github.com/user-attachments/assets/52450a28-120d-4f4e-ad7b-766a2d9d3da2" />
- Link: https://aka.ms/threatmodelingtool
- Apply STRIDE analysis to your DFD:
- Click on View -> Analysis View.
- Identify at least two possible threats for each STRIDE category
(Spoofing, Tampering, Repudiation, Information Disclosure,
Denial of Service, Elevation of Privilege).
- For each threat identified, propose at least one realistic
mitigation strategy.
- Write a description of the mitigation strategy in the justification
field, and mark the threat status as "Mitigated".
- Export your threat model (File -> Save as).
- Export a threat model report (Reports -> Create Full Report).
     
## Here is the report! It'll also be available in the files 👍    
  
[STRIDE Report!](https://github.com/user-attachments/files/35828873/Part2_STRIDE.htm)


# When AI coding assistants become the attacker's tool: analysing the Nx "s1ngularity" attack

In August 2025 an attacker abused a flawed GitHub Actions workflow to steal the publishing token for Nx, a build system with millions of weekly downloads. The poisoned versions they released tried to turn victims' own AI coding assistants into reconnaissance tools.

I picked this case for my Network Defence coursework (Year 3, LJMU) because it sits right where I want to work: AI and security colliding in the real world.

## What I did

- **Rebuilt the attack:** timeline, scale, the sectors and assets hit, and what can and can't be said about who was behind it.
- **Mapped it to the Cyber Kill Chain and MITRE ATT&CK**, technique by technique, and pulled out exactly where AI changed the attack and where it didn't.
- **Analysed the vulnerabilities** that made it possible, from the CI/CD pipeline to token handling.
- **Drew a reference attack workflow** showing how the stages connect.
- **Wrote an AI governance action plan** covering emerging AI threats, priority risks, monitoring and oversight.

## What I took away

1. **AI was the novelty, not the root cause.** The AI-assisted file discovery only worked in roughly a quarter of measured attempts. Old-fashioned pipeline weaknesses and stolen tokens did the real damage.
2. **The attack lived in trust relationships**: between a maintainer and its users, and between developers and their tools. Defence belongs at delivery, at identity and in behavioural monitoring, not at a perimeter.
3. **AI agents need to be governed like privileged identities.** The next attack will lean on them harder.

This last point is a big part of why my final-year project focuses on securing AI agents.

**Skills:** threat analysis · MITRE ATT&CK · Cyber Kill Chain · supply chain security · AI governance

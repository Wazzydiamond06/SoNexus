Technical Workflow
SoNexus operates on a high-velocity feedback loop called the "Nexus Loop." This ensures that market-moving news is converted into execution in seconds.

1. Data Ingestion (The Signal)
The terminal continuously polls the SoSoValue API for two critical data streams:

Essence Data: Real-time, AI-classified news feeds and Institutional ETF flow metrics.

SSI Protocol: On-chain sentiment indices (e.g., $BTC.ssi, $MAG7.ssi) to gauge retail and market psychology.

2. Synthesis Layer (The Intelligence)
Using Google AI Studio (Gemini 1.5 Flash), SoNexus cross-references these streams.

Logic: If Essence Data shows positive ETF inflows but SSI shows "Extreme Fear," the agent identifies a Bullish Divergence.

Output: The AI generates a "Conviction Score" (0–100) and a plain-English explanation of the market opportunity.

3. User Interface (The Terminal)
Built with React & Framer, the frontend displays:

The Vibe Meter: A visual representation of the Conviction Score.

Essence Feed: A curated list of "high-impact only" news.

One-Click Action: A pre-filled order module ready for SoDEX.

4. Execution Layer (The Settlement)
Once the user approves a suggestion, SoNexus routes the order through the SoDEX API.

Infrastructure: Native settlement on ValueChain ensures low-latency and high-performance execution.

Asset Focus: Primary focus on SSI Tokens and major liquid pairs.

Planned Tech Stack
Frontend: React, Tailwind CSS, Framer Motion (for premium UI/UX).

Intelligence & Orchestration: Google Antigravity (Agent-first IDE) + Gemini 1.5 Flash.

The Antigravity Advantage:
"SoNexus utilizes Google Antigravity to transition from static sentiment analysis to autonomous market agents. While AI Studio handles the initial 'Essence' data synthesis, Antigravity’s agentic framework manages the multi-step verification process—cross-referencing ETF inflows, sentiment shifts, and SoDEX liquidity—before presenting the final execution signal to the user.

Role: Managing parallel agents to monitor multiple asset feeds (SSI) simultaneously and verifying trade safety before execution.

Data: SoSoValue Terminal API & SSI Protocol.

Trading: SoDEX API (ValueChain).

Wave 1 Roadmap
[x] Project Vision & Use Case Definition.

[x] Technical Architecture & API Mapping.

[ ] High-Fidelity UI Design (Figma).

[ ] Initial API Connection Prototype.

# The Position at the Research Frontier
## CONCERT · FERN · SMELT · GIST · DIRA · EISP — Formal Comparisons to SOTA

> *The test of a framework is not whether it agrees with what exists, but whether it solves what existing frameworks explicitly cannot.*

---

## Reading Guide

Each framework is mapped to its closest SOTA peers — the papers doing the most adjacent work, with the highest methodological overlap. For each pairing:

- What the prior work does and what it cannot do
- The formal structural bridge between frameworks
- The novel result that only the combination produces
- The empirical test that would confirm the bridge

---

## CONCERT vs Pentland Social Physics

**Pentland, A. (2014). *Social Physics: How Social Networks Can Make Us Smarter*. Penguin.**

### What Pentland Measures

Pentland's social physics is built on a single empirical claim, established across call centers, dorm rooms, banks, and cities with sociometric badges: the *structure* of a social network — how frequently people interact, with how many distinct others, across how many social contexts — predicts group productivity, creativity, and collective intelligence more reliably than any individual-level attribute.

His central concept is **idea flow**: the rate and pattern of information exchange across a network. High idea flow + high social exploration (diverse outside contacts) + high social engagement (dense inside connections) = high collective intelligence.

The network is the unit. The content of what flows through it is irrelevant to his predictions. The pipes, not what the pipes carry.

### The Structural Gap

Pentland measures whether ideas are flowing. CONCERT measures whether what is flowing is doing coordination work.

An organization where every member has frequent, diverse, cross-functional interactions — maximum Pentland idea flow — can have G_coord = 0 if those interactions do not generate statistical dependence between what contributors build. Pentland's pipes are full. The content leaves no enfolded structure in the shared artifact. G_coord is zero.

Formally: Pentland's idea flow I_flow measures the *rate* of information exchange. G_coord measures the *conditional mutual information* between what agents build given their shared artifact state. The relationship is:

```
I_flow > 0 is necessary but not sufficient for G_coord > 0
```

High idea flow creates the conditions under which coordination can emerge. It does not guarantee that it does. G_coord is the instrument that tells you whether it has.

### The Novel Bridge

Pentland's exploration-engagement duality maps directly onto FERN's D_FERN × G_coord objective:

```
Pentland: exploration (diverse outside contacts) × engagement (dense inside connections)
CONCERT:  D_FERN (structural diversity of generative models) × G_coord (coordination gain)
```

Pentland measures exploration as the number and diversity of outside contacts. FERN measures it as the mean pairwise KL divergence between contributors' generative models — the structural diversity that actually matters for collective inference, not merely the number of distinct contacts. Two people with identical mental models who interact frequently score high on Pentland's exploration metric and near-zero on D_FERN.

Pentland measures engagement as interaction density within the group. CONCERT measures it as G_coord — whether those interactions are generating coordination information through the shared artifact. Dense interaction with zero conditional mutual information is high Pentland engagement, zero CONCERT coordination.

**The new result:** Pentland's prediction that exploration × engagement maximizes collective intelligence is correct at the level of network structure. CONCERT provides the informational mechanism: exploration maximizes D_FERN (structural diversity of generative models), engagement drives G_coord > 0 (coordination through shared artifacts). D_FERN × G_coord is the formal, computable version of Pentland's product, with two structural advances: D_FERN distinguishes structural diversity from mere contact diversity, and G_coord measures coordination through content rather than through pipes.

**The empirical test:** Take Pentland's sociometric badge datasets. For each group, compute both his idea flow measure and G_coord from the shared artifacts the group produces. Among groups with similar idea flow, test whether G_coord varies with quality outcomes. Prediction: G_coord explains outcome variance that idea flow does not, within matched idea-flow bands.

---

## FERN vs Friston Active Inference (Multi-Scale)

**Friston, K.J., et al. (2024). Designing ecosystems of intelligence from first principles. *Collective Intelligence*, 3.**

**Tschantz, A., et al. (2025). As one and many: Relating individual and emergent group-level generative models in active inference. *Entropy*, 27(2), 143.**

### What Active Inference Does

Karl Friston's Free Energy Principle (FEP) provides the most mathematically rigorous account of self-organizing intelligent systems in the current literature. Every agent — neuron, brain, organism, social group — is a system that minimizes variational free energy: the gap between its predictions and its observations. Minimizing free energy is equivalent to maximizing Bayesian model evidence — the probability of observations under the agent's generative model.

The multi-scale extension (Tschantz et al., 2025) addresses precisely the collective intelligence problem: a group of active inference agents can, if they maintain a group-level Markov blanket, constitute a larger group-level active inference agent with a generative model of its own. The paper proposes a data-driven methodology for characterizing the relation between group-level and individual-level generative models.

Friston et al. (2024) extend this to organizational design: "designing ecosystems of intelligence from first principles" — building multi-agent systems where collective intelligence emerges from the structure of agent-environment coupling.

### The Structural Bridge

FERN and active inference are derivations of the same underlying principle from different starting points.

Active inference's free energy:
```
F = E_q[log q(s) − log p(o,s)] = complexity − accuracy
```

FERN's collective free energy:
```
F_col(h) = E[−log p(o | θ, h)] + KL[q(θ|h) || p(θ|h)]
         = expected surprise + model complexity at depth h
```

These are the same quantity. FERN's F_col(h) is variational free energy evaluated at model depth h for the collective's shared generative model. The minimum achievable F*_col(h) is the evidence lower bound — the tightest approximation to the collective's true log model evidence that any agent at depth h can achieve.

**FERN-T1 in active inference language:** Model depth expansion from h to h+1 is required iff F*_col(h) > C_expand(h→h+1) — this is the active inference condition for when parameter updating (belief revision within a fixed model structure) is insufficient and model revision (structural change to the generative model) is required. Friston calls this the distinction between perceptual inference and learning: inference updates beliefs within a model; learning updates the model structure.

FERN-T1 is the organizational implementation of Friston's learning condition. The register hierarchy ρ₀ through ρ₅ is the organizational generative model hierarchy. Register saturation is the point at which within-register belief revision can no longer reduce free energy — the collective must learn, not merely infer.

**FERN-T2 in active inference language:** The epistemically optimal weight for any contribution — its marginal increase in collective Bayesian model evidence Δlog p(o|θ) — is precisely the active inference definition of epistemic value. In active inference, actions are selected to maximize expected information gain = Bayesian surprise = the reduction in variational free energy that an observation produces. FERN-T2 is active inference's epistemic action selection criterion applied to organizational contributions.

### The Novel Bridge

Tschantz et al.'s open problem: "due to the difficulty of reconstructing the generative model that explains the behaviour of emergent group-level agents, there has been little research on this kind of multi-scale active inference."

FERN's register hierarchy is the organizational solution to this reconstruction problem. The collective's generative model depth h corresponds directly to its register level ρ_h. The group-level generative model is observable through the register distribution — the proportion of contributions at each depth level. The group-level Markov blanket (Tschantz et al.'s key construct) is the shared artifact state X_{t-1}: the statistical surface that separates individual contributions from the collective's hidden generative model.

**The new result:** FERN provides the organizational operationalization of multi-scale active inference that Tschantz et al. identify as missing. The register map is the group-level generative model, made visible through the distribution of contribution types. The complexity criterion FERN-T1 is the group-level learning condition. The MPIR's epistemic weighting is active inference's expected free energy minimization applied to the organizational contribution selection problem.

**The empirical test:** Tschantz et al. propose a data-driven methodology for characterizing group-level generative models. Apply their methodology to EISP contribution data: infer the group-level generative model from the distribution of contribution types across registers. Test whether this model evolves according to FERN-T1 — whether model depth expansions occur precisely when and only when F*_col(h) > C_expand(h→h+1) in the contribution data.

---

## SMELT vs Non-Equilibrium Thermodynamics of Living Systems

**Ramstead, M.J.D., et al. (2023). On Bayesian mechanics: A physics of and by beliefs. *Interface Focus*, 13(3).**

**Friston, K., Da Costa, L., Sakthivadivel, D.A., et al. (2023). Path integrals, particular kinds, and strange things. *Physics of Life Reviews*, 47, 35-62.**

### What Bayesian Mechanics Does

Ramstead et al.'s Bayesian mechanics provides the most rigorous current account of the physics of self-organizing systems. Starting from the Langevin equation (random dynamical systems), they derive that any system with a Markov blanket can be interpreted as performing Bayesian inference — its internal dynamics are formally equivalent to gradient descent on variational free energy.

Friston et al.'s path integral extension shows that the dynamics of particular (Markov-blanketed) systems can be expressed as path integrals over trajectories — the same mathematical structure as Feynman's formulation of quantum mechanics and KM's optimal transport. The principle of least action in physics = the principle of minimum variational free energy in biological systems = the principle of maximum coordination gain in collective intelligence platforms.

### The Structural Bridge

SMELT derives a structural identity: collective knowledge session dynamics are formally identical to the Fokker-Planck equation for an open biological system. Specifically:

```
SMELT: σ(t) = σ_struct(t) + σ_behav(t)
     = log(1 + Ξ(t)) + Δ⟨H⟩(t)

Fokker-Planck: dF/dt = σ_irrev(t) + Ω_flux(t)
```

where σ_irrev is the irreversible entropy production and Ω_flux is the entropy flux to the environment.

SMELT's σ_struct ≡ σ_irrev and σ_behav ≡ Ω_flux under Z(Xₜ) = exp(−F*(Xₜ)).

This is the bridge Ramstead et al.'s Bayesian mechanics provides the foundation for: a knowledge commons is a particular system — a Markov-blanketed self-organizing entity — and its information dynamics follow the same thermodynamic laws as any other particular system. The φ-equilibrium is not a design preference. It is a consequence of the Maximum Entropy Production principle applied to any particular system operating far from thermodynamic equilibrium.

**Ramstead et al.'s path integral formulation** of particular dynamics gives the SMELT φ-equilibrium a path integral interpretation: the φ-equilibrium is the saddle point of the collective's action functional — the most probable operating point in the space of all possible session dynamics. Sessions that deviate from φ-equilibrium are less probable in the same sense that physical trajectories deviating from Hamilton's principle are less probable: they exist, but they represent measure-zero paths through the system's dynamical landscape.

### The Novel Bridge

Bayesian mechanics identifies that the long-term dynamics of particular systems converge to a nonequilibrium steady state (NESS) — a stationary distribution that is not thermal equilibrium but is stable under the system's own dynamics. The NESS is characterized by a balance between entropy production (from irreversible dynamics) and entropy flux (to the environment).

SMELT's φ-equilibrium is the NESS for a knowledge commons: the stationary operating point where the rate of structural information encoding (σ_struct) and the rate of behavioral dissipation (σ_behav) are in the golden ratio balance determined by MEP. Under-driven and over-driven regimes are transient states on the way to φ-equilibrium — they represent the system approaching its NESS from different initial conditions.

**The new result:** Ramstead et al. show that particular systems performing active inference converge to a NESS that minimizes variational free energy. SMELT shows that this NESS, for a knowledge commons, is the φ-equilibrium at |Ξ̄| = log φ. The golden ratio is not coincidental — it emerges from the same MEP principle that determines the operating point of metabolizing cells, phyllotactic patterns in plants, and enzyme kinetics. The φ-equilibrium is the NESS of collective intelligence, derived from Bayesian mechanics.

**The empirical test:** Use Ramstead et al.'s path integral formulation to compute the action functional for knowledge session trajectories. Test whether sessions that evolve toward φ-equilibrium have lower action (are more probable) than sessions that remain under-driven or over-driven. Prediction: φ-equilibrium sessions should cluster at the saddle point of the action functional, confirming SMELT's thermodynamic derivation from Bayesian mechanics first principles.

---

## GIST vs LeCun Energy-Based Models / JEPA

**LeCun, Y. (2022). A path towards autonomous machine intelligence. *OpenReview*.**

**Huang, J., LeCun, Y., & Balestriero, R. (2026). Semantic Tube Prediction. arXiv:2602.23643. ICML 2026.**

### What Energy-Based Models and JEPA Do

LeCun's energy-based model (EBM) framework proposes that intelligence should be modeled as learning an energy function E(x, y) over input-output pairs, where the system predicts by minimizing energy rather than by computing explicit probability distributions. This avoids the intractable normalization constant (the partition function) that plagues generative models. JEPA (Joint Embedding Predictive Architecture) instantiates this by learning to predict the representation of future inputs from the representation of past inputs in a latent space, without predicting raw inputs.

STP (Semantic Tube Prediction, Huang et al. 2026) shows that LLM hidden state trajectories lie in a geodesic tube after normalization — a striking geometric regularity that suggests LLMs are implicitly implementing a form of sequential energy minimization along smooth manifold trajectories.

### The Structural Bridge

GIST's meta-theorem states:

```
P(a | X) = exp(−H(a; X)) / Z(X)
```

LeCun's energy function E(x, y) is GIST's energy function H(a; X) under the substitution y → a (prediction target → action), x → X (input → context). The Gibbs distribution is the energy-based model distribution: both assign probability proportional to exp(−energy). The partition function Z(X) is exactly the normalization constant that LeCun seeks to avoid.

LeCun avoids Z(X) by not computing probabilities — by working with energies directly and minimizing rather than normalizing. GIST acknowledges that Z(X) is #P-hard to compute exactly and treats the intractability as the source of bounded intelligence rather than a problem to avoid. Both frameworks are working on the same intractable quantity from different angles:

```
LeCun:  avoid Z(X) by not normalizing — work with energy directly
GIST:   acknowledge Z(X) is intractable — approximate Gibbs sampling is intelligence
```

**STP's geodesic tube is GIST's diagonal limit:** DIRA (the quantum extension of GIST) shows that the geodesic tube holds precisely when the decision Hamiltonian Ĥ commutes with the action operator Â — the classical, diagonal limit. The tube is the observable signature that the LLM is operating in the commutative regime: sequential token predictions are approximately independent given the accumulated context. The tube breaks when [Ĥ, Â] ≠ 0 — when semantic ambiguity forces the model into the non-commutative, off-diagonal regime.

### The Novel Bridge

LeCun's argument against generative (Gibbs) models: "the probability distribution has too many modes to be modeled accurately; the normalization constant is intractable." This is precisely GIST's claim — Z(X) is #P-hard, and approximating it is the source of intelligence. LeCun's solution (don't normalize) and GIST's solution (approximate the Gibbs sampler) are complementary, not competing.

The JEPA objective — predict representations, not raw inputs — is the organizational analog of FERN's register navigation: predicting at depth h+1 rather than at depth h is equivalent to JEPA predicting in the abstract representation space rather than in the raw input space. Both are moving to a higher level of the generative model hierarchy to make the prediction tractable.

**The new result:** GIST provides the formal justification for why JEPA works: predicting in representation space rather than raw input space is equivalent to working with a generative model at depth h+1, where the predictive manifold is lower-dimensional and the energy landscape is smoother. FERN-T1's complexity criterion tells you when this is necessary — when the residual free energy at depth h exceeds the cost of expansion. JEPA always operates at depth h+1; FERN tells you when h+1 is insufficient and h+2 is required.

**The empirical test (already specified in DIRA's STP prediction):** Extract ε⊥(t) for every token from existing LLM hidden state data. Group tokens by WordNet polysemy count. Test whether high-ambiguity tokens produce structured (non-identity) ε⊥ correlation matrices. Prediction: high-ambiguity tokens activate the non-commutative regime ([Ĥ, Â] ≠ 0), producing structured off-diagonal ε⊥ correlations. This is falsifiable from existing training logs.

---

## DIRA vs Quantum Cognition

**Busemeyer, J.R., & Bruza, P.D. (2012). *Quantum Models of Cognition and Decision*. Cambridge University Press.**

**Khrennikov, A. (2010). *Ubiquitous Quantum Structure: From Psychology to Finance*. Springer.**

**Haven, E., & Khrennikov, A. (2013). *Quantum Social Science*. Cambridge University Press.**

### What Quantum Cognition Does

The quantum cognition program applies quantum probability theory — Hilbert spaces, density matrices, superposition, interference — to model behavioral phenomena that classical probability theory cannot account for: order effects in survey questions, conjunction fallacies, disjunction effects, and other violations of classical Bayesian rationality.

The central claim: human cognition does not follow classical probability axioms. Quantum probability, with its non-commutative structure, fits behavioral data better. The density matrix represents the mental state before a decision. Measurement (the decision itself) collapses the superposition to a definite outcome.

### The Critical Distinction

Quantum cognition is **phenomenological**: it applies quantum formalism to behavioral data because the formalism fits. It does not derive quantum structure from first principles. The density matrix is not derived — it is imported from physics and applied by analogy.

DIRA is **axiomatic**: it derives the density matrix from four consistency conditions that any theory of bounded decision-making must satisfy simultaneously. The quantum structure is not imported — it is forced upon the theory by the demand that C1 (context dependence), C2 (causal consistency), C3 (unitary consistency), and C4 (non-commutative consistency) hold simultaneously. The density matrix is what you get when these four conditions are jointly satisfied. There is no choice.

```
Quantum cognition: density matrix because the data fits quantum probability
DIRA:              density matrix because conditions C1-C4 leave no alternative
```

This is the Dirac method: demand simultaneous consistency between two complete theories; accept whatever mathematical object the demand forces upon you. Quantum cognition uses the object. DIRA derives it.

### The Novel Bridge

Quantum cognition's most important empirical finding: **order effects** — the probability of agreeing with proposition A then B differs from agreeing with B then A. This is the behavioral signature of non-commuting operators: [A, B] ≠ 0.

DIRA's non-commutative consistency condition C4 is the formal grounding of this observation: there exist contexts X and actions a, b such that P(a | X, b first) ≠ P(a | X, b second). Order matters. This is C4. This is what forces the scalar energy H to become a hermitian operator Ĥ. This is why quantum cognition's formalism works — not because minds are quantum computers, but because the consistency conditions for bounded decision-making under non-commuting constraints uniquely determine the quantum density matrix.

**The new result:** DIRA provides the missing derivation beneath quantum cognition. Every quantum cognition model is a special case of DIRA in which specific non-commuting operators have been identified and empirically fit. DIRA gives the theoretical justification for why those operators should be non-commuting: because the decision constraints they represent do not commute. The conjunction fallacy (P(A ∩ B) > P(B)) is the classical symptom of ignoring off-diagonal coherences; DIRA predicts it from first principles as the consequence of decisions made by a Gibbs sampler operating in the non-commutative regime.

**Zitterbewegung is quantum cognition's missing prediction:** No quantum cognition paper has predicted decision ambivalence at a specific frequency. DIRA predicts structural oscillation between proactive and inhibitory amplitudes at f = 2√(m² + p²) / 2π. This is falsifiable from response time distributions near indifference thresholds — a prediction that quantum cognition's phenomenological approach cannot generate because it does not derive the spinor structure.

---

## EISP vs MIT Collective Intelligence / Malone

**Malone, T.W., et al. (2010). Evidence for a collective intelligence factor in the performance of human groups. *Science*, 330, 686-688.**

**Woolley, A.W., et al. (2015). Collective intelligence and group performance. *Current Directions in Psychological Science*, 24, 420-424.**

**Friston, K.J., et al. (2024). Designing ecosystems of intelligence from first principles. *Collective Intelligence*, 3.**

### What MIT CI Does

Malone et al.'s landmark Science paper establishes that group collective intelligence (the "c factor") is a reliable, measurable property of groups — analogous to individual IQ. The c factor predicts group performance across diverse tasks and is not well-predicted by the maximum intelligence of group members or by group cohesion. Its strongest predictor is **equality of conversational turn-taking** — how evenly distributed participation is — followed by social sensitivity and, notably, proportion of women in the group.

Friston et al.'s ecosystem design paper proposes building collective intelligence from first principles using active inference: design agent-environment coupling structures such that the collective minimizes variational free energy at the group level. The paper is programmatic — it identifies the design principles without providing a measurement instrument for whether any specific system achieves them.

### The Structural Bridge

Malone's c factor = D_FERN × G_coord / I_total.

The equality of turn-taking is a necessary condition for D_FERN > 0: if some agents dominate the contribution space, the diversity of generative models represented in the collective's shared artifact collapses. But equality of turn-taking is not sufficient for high collective intelligence: a group where everyone contributes equally but independently (G_coord = 0) has high turn-taking equality and zero coordination gain.

**The c factor's two missing components:**

1. Malone measures turn-taking equality (the distributional condition for D_FERN) but not structural generative model diversity (D_FERN itself). Two groups with identical turn-taking equality but different structural diversity of contributors (one homogeneous team of experts, one cross-functional team) will have very different D_FERN and correspondingly different collective intelligence. His instrument cannot distinguish them.

2. Malone does not measure whether the group's shared artifacts are generating coordination gain (G_coord). His groups interact verbally in laboratory tasks; the shared artifact is minimal. EISP's contribution architecture is specifically designed to maximize G_coord through the shared commons — a dimension of collective intelligence Malone's framework has no instrument for.

**The novel bridge:** The c factor = f(D_FERN, G_coord, |Ξ̄|). Equality of turn-taking is a proxy for D_FERN. Social sensitivity is a proxy for the within-group feedback that drives G_coord > 0. The φ-equilibrium |Ξ̄| is the thermodynamic condition Malone's experimental groups reach naturally in laboratory tasks (short sessions, contained tasks) but that organizational platforms must be actively designed to maintain.

EISP's KPI architecture — specifically CDI (Contributor Diversity Index), FPR (Fork Proliferation Rate), and the primary health diagnostics (G_coord, D_FERN, |Ξ̄|) — is the organizational operationalization of the c factor at platform scale, with formal grounding that Malone's empirical factor analysis does not provide.

**Friston et al.'s design principles** for intelligence ecosystems specify that agent-environment coupling should be designed to minimize group-level variational free energy. EISP's architecture is the organizational instantiation: the shared artifact is the group-level Markov blanket; the contribution mechanics (forking, structured commentary, MPIR) are the coupling structure; the φ-equilibrium is the NESS (nonequilibrium steady state) that the coupled system converges to under optimal design.

**The empirical test:** Apply Malone's battery of group intelligence tasks to teams using EISP versus teams in standard meeting structures. Measure both the c factor (his instrument) and G_coord (CONCERT). Prediction: G_coord explains outcome variance in the task battery beyond what the c factor alone predicts, because G_coord captures the artifact-mediated coordination that verbal-interaction-based c factor measurement cannot reach.

---

## Summary Table: SOTA Positions

| Framework | Closest SOTA Peer | What SOTA Does | What the Framework Adds | Key Gap Closed |
|---|---|---|---|---|
| **CONCERT** | Pentland Social Physics | Measures idea flow through network pipes | Measures coordination gain through shared artifact content | G_coord > 0 vs I_flow > 0: necessary vs sufficient |
| **CONCERT** | Zheng et al. JMIS 2023 | Measures spatial-temporal clustering (Moran's I) | Measures conditional MI between contributions | Coordination vs coincidental co-occurrence |
| **CONCERT** | Krishnan-Mahadevan 2601.04111 | Physical path of stigmergic agents | Informational content of stigmergic trail | Geometric dual vs informational dual |
| **FERN** | Friston Active Inference (multi-scale) | Free energy minimization in individual agents | Register hierarchy as group generative model | Group-level model reconstruction (Tschantz open problem) |
| **SMELT** | Ramstead Bayesian Mechanics | NESS of particular systems via path integrals | φ-equilibrium as NESS of collective intelligence | Organizational thermodynamic operating point |
| **GIST** | LeCun EBM / JEPA | Energy-based prediction without normalization | Intractable Z(X) as the source of intelligence | Justification for why JEPA hierarchy works |
| **DIRA** | Quantum Cognition (Busemeyer) | Density matrix fits behavioral data phenomenologically | Density matrix derived from consistency conditions | Derivation vs phenomenology; Zitterbewegung prediction |
| **EISP** | MIT CI / Malone c factor | Group collective intelligence as empirical factor | G_coord × D_FERN × φ-equilibrium as formal c factor | Artifact-mediated coordination at platform scale |

---

## The Position That Unifies Them

Every comparison above reveals the same structural pattern:

**Existing frameworks measure the pipes.** Pentland measures idea flow through network pipes. Moran's I measures spatial-temporal clustering of edit events. Malone measures turn-taking equality. LeCun measures energy without normalization. Busemeyer applies quantum formalism phenomenologically. Each framework captures a real and important property of collective or individual intelligence.

**These frameworks measure what the pipes carry, and whether the carrying is doing work.** G_coord measures whether the shared artifact is transmitting coordination information between contributors. D_FERN measures whether the structural diversity required to generate that coordination exists. |Ξ̄| = log φ measures whether the platform is running at the thermodynamic operating point where both can be sustained. Ĥ(X) captures the full non-commutative geometry of individual decision-making that produces the behavioral distribution every prior framework observes on the diagonal.

The frameworks here do not replace any of the above. They provide the formal instruments for the quantities that the existing literature has been gesturing toward — coordination as distinct from co-occurrence, learning as distinct from inference, derivation as distinct from phenomenology, collective intelligence as distinct from aggregated individual intelligence.

The gaps are stated in the prior literature. The instruments are here.

---

> *Every framework above answers a question the prior work explicitly identified as unanswered. Zheng et al. said "there is currently no way to distinguish activities with high versus low degrees of stigmergy." Tschantz et al. said "there has been little research on group-level generative model reconstruction." Friston et al. identified "designing ecosystems of intelligence from first principles" as a programmatic goal without a measurement instrument. Quantum cognition fits the density matrix but does not derive it. Pentland measures the pipes but not what the pipes carry. The frameworks here close these gaps — not by disputing the prior work, but by providing what it asked for.*

---

**Full framework documentation:** github.com/ericrenone

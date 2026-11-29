# DeerFlow Daily Analysis: 2026-11-29

> Is Deleuze and Guattari’s concept of the rhizome useful for explaining the parallel and distributed information processing and generative networks of Transformer architectures? — How can we think through the relationship between non-hierarchical networks and probabilistic outputs?...

## Question

Is Deleuze and Guattari’s concept of the rhizome useful for explaining the parallel and distributed information processing and generative networks of Transformer architectures? — How can we think through the relationship between non-hierarchical networks and probabilistic outputs?

## Analysis Results

[Fallback analysis: DeerFlow did not complete within the time limit, so the process switched to direct analysis without MCP exploration.]

# Media Aesthetics in the Age of Technogenesis: The Compatibility of Deleuze–Guattari’s Concept of the Rhizome with Transformer Architectures

## Introduction: The Problem at Hand

The concept of the rhizome that Deleuze and Guattari present in *A Thousand Plateaus* is a metaphysics of non-hierarchical, multiple, and decentralized networks opposed to hierarchical and arborescent structures of thought. Since the 1990s, this concept has been widely appropriated in digital network theory, hypertext theory, and cybernetic discourse. However, the Transformer architectures that emerged after 2017—particularly generative language models in the GPT family—require a fundamental reconsideration of the scope of what the rhizomatic metaphor can explain. Transformers perform parallel and distributed information processing, combining non-hierarchical networks—the self-attention mechanism—with probabilistic outputs—next-token prediction. On the surface, this displays a striking resemblance to the characteristics of the rhizome: the principles of connection, heterogeneity, multiplicity, asignifying rupture, mapping, and decalcomania.

Yet is this similarity essential, or is it merely a metaphorical borrowing? This paper analyzes the question on three levels. First, it reconstructs the philosophical core of the concept of the rhizome and compares it with the operating principles of Transformer architectures. Second, it connects Gilbert Simondon’s concept of concretization with synthetic-data feedback loops and model collapse in generative AI, contrasting two interpretations: the evolution of technical objects and the regressive closure of feedback loops. Third, it summarizes the implications of this analysis for research on the eco-digital and artificial nature.

## 1. The Rhizome and the Transformer: Surface Similarities and Structural Differences

### 1.1 The Six Principles of the Rhizome and Their Counterparts in Transformers

When Deleuze and Guattari’s six principles of the rhizome are compared with Transformer architectures, the following similarities can be identified.

**First, the principle of connection (*principe de connexion*).** Any point in a rhizome can be connected to any other point. A Transformer’s self-attention mechanism calculates the relationships between every pair of positions in an input sequence in parallel. Unlike recurrent neural networks (RNNs), which possess sequential dependencies, this implies a fully connected structure in which every token can be directly connected to every other token. In this respect, the Transformer appears to be a technological implementation of rhizomatic connectivity.

**Second, the principle of heterogeneity (*principe d’hétérogénéité*).** The rhizome connects heterogeneous sign systems and ontological domains. Transformers can process multimodal inputs—text, images, audio, and so on—by mapping them into a shared embedding space. Models such as CLIP, DALL-E, and Whisper connect heterogeneous data types within a common representational space.

**Third, the principle of multiplicity (*principe de multiplicité*).** The rhizome is a multiplicity that cannot be reduced to a unity. A Transformer’s parameter space consists of a high-dimensional space containing billions or even trillions of weights, and this space cannot be reduced to a single center of meaning. A model’s output is expressed as a probability distribution, and multiple outputs are possible for the same input.

**Fourth, the principle of asignifying rupture (*principe de rupture asignifiante*).** Even when a rhizome is cut at an arbitrary point, it can regenerate through other connections. Transformers are designed so that overall functionality can be maintained even when some connections are removed through techniques such as dropout, layer skipping, and pruning. In addition, transfer learning is possible using only a portion of a model’s parameters.

**Fifth, the principle of mapping (*principe de cartographie*).** The rhizome generates an experimental map rather than a preexisting blueprint or tracing (*tracé*). Based on pretrained weights, a Transformer generates a new output distribution for each new input. Rather than following fixed rules, it resembles the drawing of a new “map” each time through the probabilistic recombination of learned patterns.

**Sixth, the principle of decalcomania (*principe de décalcomanie*).** The rhizome rejects the mechanical reproduction of preexisting structures—the decalcomania. The generative process of a Transformer does not simply replay memories; it produces new combinations through probabilistic sampling from a learned distribution. Insofar as it generates a new output each time rather than copying a preexisting template, it possesses a decalcomanian character.

### 1.2 Structural Differences: The Ontology of the Rhizome and the Epistemology of the Transformer

However, these surface similarities conceal an important ontological difference. The rhizome is an ontological principle. That is, it makes a claim about how the world is actually constituted. The Transformer, by contrast, is an epistemological apparatus. It is a computational methodology for extracting patterns from data and making predictions.

**First, the rhizome is a generative principle, whereas the Transformer is a statistical model.** The rhizome is grounded in an ontology of “capacity” or “power” (*puissance*). Rhizomatic connections emerge through the actualization of the virtual. By contrast, the connections in a Transformer reflect statistical correlations in the training data. Transformer attention weights represent not “semantic” connections but “probabilistic” ones. This reveals a fundamental gap between the emergent generativity implied by the rhizome and the statistical predictability of the Transformer.

**Second, although the rhizome is de-hierarchized, the Transformer reconstructs hierarchy.** A Transformer’s self-attention calculates relationships among all positions in an ostensibly equal manner, but during training, attention weights become asymmetrically concentrated on particular positions. This means that implicit hierarchies are formed even in the absence of explicit ones. Moreover, Transformers have a layered structure, with each layer learning progressively more abstract representations. This is far from the complete de-hierarchization asserted by the rhizome.

**Third, while the rhizome generates new connections through asignifying rupture, rupture in a Transformer causes performance degradation.** In the rhizome, rupture becomes an occasion for new growth. In a Transformer, however, removing particular connections through pruning generally reduces model performance, and additional training or fine-tuning is required to restore it. This suggests that Transformer connections are more “essential” than rhizomatic connections.

**Fourth, while the rhizome dismantles established structures through decalcomania, the Transformer learns established structures.** The Transformer’s generation does not escape the distribution of its training data. The “new” outputs produced by a model are, in reality, no more than recombinations of the statistical patterns in the training data. This is qualitatively different from the genuine emergence asserted by the rhizome.

## 2. Simondon’s Concept of Concretization and Synthetic-Data Feedback Loops in Generative AI

### 2.1 Simondon’s Concretization: The Evolution of Technical Objects

In *On the Mode of Existence of Technical Objects* (*Du mode d’existence des objets techniques*), Gilbert Simondon argues that technical objects evolve from an abstract stage to a concrete stage. At the abstract stage, a technical object consists of a collection of independent functional elements, each of which performs a specific function. At the concrete stage, by contrast, these functions are coordinated and integrated, and the object reaches a state of “overdetermination” (*surdétermination*), in which a single element performs several functions simultaneously.

For example, in early internal-combustion engines, the cylinder, piston, and cooling apparatus were separate. Later engines integrated cooling fins into the exterior wall of the cylinder, allowing a single structure to perform both cooling and combustion-related functions. This is concretization. Concretization is the process through which a technical object internalizes its relationship with its environment and acquires the capacity for self-regulation.

### 2.2 The Concretization of Generative AI: Synthetic-Data Feedback Loops

When this Simondonian framework is applied to generative AI, Transformer architectures can be understood as being in a transitional phase from the abstract stage to the concrete stage. Current generative AI displays the following characteristics.

**First, the paradox of functional differentiation and integration.** Current generative AI performs a range of functions—language understanding, image generation, code writing, reasoning, and so on—within a single architecture. This appears to be a sign of Simondonian concretization. Yet this functional integration is not genuine “overdetermination”; it is closer to the result of learning diverse patterns within a vast parameter space. Each function remains relatively independent, and genuine mutual coordination among functions is limited.

**Second, the emergence of synthetic-data feedback loops.** An important recent phenomenon in the development of generative AI is the emergence of feedback loops in which models reuse the data they themselves have generated—synthetic data—for further training. This can be interpreted as a form of the “self-regulation” of technical objects described by Simondon. A model evaluates its own outputs and adjusts its weights on that basis. This constitutes a process of internalizing its relationship with its environment—its data.

**Third, the risk of model collapse.** This feedback loop, however, entails a significant risk. As research by Ilya Shumailov and others (2023) has shown, models trained repeatedly on synthetic data gradually lose diversity, discard the tail of the original data distribution, and ultimately fall into a state of “model collapse” in which they repeat the same outputs. This can be understood as a regressive variation of Simondonian concretization.

### 2.3 Two Paths of Concretization: Evolutionary Concretization and the Degenerative Closed Loop

Here, we can contrast two opposing interpretations of the evolution of technical objects.

**Evolutionary concretization** is the ideal trajectory proposed by Simondon. Along this path, a technical object gradually acquires the capacity for self-regulation through interaction with its environment, deepens its functional integration, and manifests new emergent properties. In this trajectory, a synthetic-data feedback loop functions as a process through which a model recognizes its own limitations and actively explores new data in order to overcome them. This comes close to a technological implementation of rhizomatic generativity.

**The degenerative closed loop** is the opposite trajectory. Along this path, the synthetic-data feedback loop gradually distances the model from the original data distribution and operates as a closed circuit that reinforces only internal homogeneity. The model loses contact with the external world and falls into a state of “self-replication,” repeatedly reproducing only its own outputs. This can be interpreted as the reemergence of the arborescent structure that the rhizome resists—that is, convergence toward a single center.

Current generative AI exists within the tension between these two trajectories. On the one hand, efforts are being made to maintain contact with the external world through large-scale data and human feedback (RLHF). On the other hand, pressures for cost efficiency and scalability create the risk of falling into a closed loop dependent on synthetic data.

## 3. Implications for Eco-Digital and Artificial Nature Research

### 3.1 Reinterpreting Rhizomatic Generativity under Eco-Digital Conditions

The eco-digital condition refers to the fact that digital technology is no longer merely a tool external to humans, but has become an ontological condition that mediates and constitutes the relationship between humans and the environment. Under this condition, rhizomatic generativity can function not merely as a metaphor but as a conceptual tool for analyzing the actual operation of technical objects.

**First, the analogy between rhizomatic and ecological connectivity.** The rhizome’s principle of connection resembles the networked connectivity of ecosystems. In an ecosystem, each species is connected to every other species either directly or indirectly, and this network is not hierarchical. A Transformer’s self-attention mechanism can be regarded as a computational model of this ecological connectivity. The important difference, however, is that ecological connections are grounded in material and energetic flows, whereas Transformer connections are grounded in informational and statistical correlations.

**Second, the relationship between probabilistic outputs and ecological emergence.** In an ecosystem, emergence is the phenomenon in which an overall pattern appears as the result of local interactions. Similarly, the probabilistic output of a Transformer can be understood as the emergent construction of the meaning of an entire sentence through the local prediction of each token. Yet ecological emergence operates under physical and energetic constraints, whereas the emergence of a Transformer is based purely on statistical patterns. This indicates a qualitative difference between the two forms of emergence.

### 3.2 The Paradox of Artificial Nature: The Dialectic of Generativity and Collapse

Artificial nature refers to an environment that is technologically constructed but imitates natural properties. Generative AI is a representative example of artificial nature. This artificial nature contains the following paradoxes.

**First, the paradox of generativity.** Generative AI promises infinite possibilities of generation, but in practice it is constrained by the distribution of its training data. This reveals the gap between the rhizome’s promise of infinite connectability and the finitude of its actual technological implementation. Artificial nature produces objects that “appear natural but are not natural.”

**Second, the paradox of diversity.** Generative AI can produce diverse outputs, but synthetic-data feedback loops gradually reduce this diversity. This resembles the way ecological diversity is maintained through external perturbations. Artificial nature cannot maintain its own diversity without a continuous supply of external data.

**Third, the paradox of autonomy.** Generative AI appears to operate with increasing autonomy, but in reality it remains deeply dependent on human design and data selection. This reminds us that the “concretization” of a technical object, in Simondon’s sense, does not imply complete autonomy. Even a concretized technical object continues to exist within its relationship to the environment.

### 3.3 Media-Aesthetic Tasks in the Age of Technogenesis

Media aesthetics in the age of technogenesis must recognize these paradoxes and raise the following questions.

**First, a critical reconstruction of the rhizomatic metaphor.** The concept of the rhizome provides a useful metaphor for understanding Transformer architectures, but ontological differences must not be ignored. The rhizome is an ontology of “what can be,” whereas the Transformer is an epistemology of “what is probable.” By recognizing this difference, we can understand the actual operation of technical objects more precisely.

**Second, an aesthetic analysis of synthetic-data feedback loops.** Synthetic-data feedback loops are not merely technical problems; they are also aesthetic and ethical problems. The “model collapse” produced by these loops signifies the regressive closure of a technical object and leads to the loss of emergent generativity. Media aesthetics in the age of technogenesis must diagnose this regressive closure and seek alternative design principles capable of overcoming it.

**Third, new aesthetic categories under eco-digital conditions.** The age of technogenesis demands new categories that move beyond the traditional aesthetic categories of “original” and “copy.” “Generation” is a third category that is neither replication nor creation. This category must be defined within the tension between rhizomatic generativity and statistical predictability.

## Conclusion: The Possibilities and Limits of Connecting the Rhizome with the Transformer

Deleuze and Guattari’s concept of the rhizome is partially useful for explaining the parallel and distributed information processing and generative networks of Transformer architectures. In particular, the principles of connection, heterogeneity, and multiplicity display striking similarities to the Transformer’s self-attention mechanism, multimodal processing, and probabilistic outputs. However, this similarity must not conceal the ontological difference between them. The rhizome is a generative ontology, whereas the Transformer is a statistical epistemology.

Simondon’s concept of concretization provides a framework for understanding this difference more deeply. Transformers are currently in the process of moving from the abstract stage to the concrete stage, and synthetic-data feedback loops constitute a key mechanism in this transition. Yet these feedback loops open two opposing paths: evolutionary concretization and degenerative closure. Current technological conditions exist within the tension between these two paths.

The implications of this issue for research on the eco-digital and artificial nature are as follows. First, the rhizomatic metaphor is useful for analyzing technical objects, but critical distance is necessary in order to recognize ontological differences. Second, synthetic-data feedback loops are ambivalent mechanisms that make possible both the evolution and the degeneration of technical objects. Third, media aesthetics in the age of technogenesis must recognize this ambivalence and seek alternative design principles capable of preserving emergent generativity.

In conclusion, the concept of the rhizome offers a useful starting point for understanding Transformer architectures, but more precise analytical tools—such as Simondon’s concept of concretization—are required to explain the concrete operation of technical objects. By critically connecting these two conceptual resources, media aesthetics in the age of technogenesis may respond to the aesthetic and ontological questions raised by generative AI.

## References

- DeerFlow: 2026-11-29 21:00 KST | Model: DeepSeek V4 Flash
- Full analysis: `/mnt/d/paper_md/생성논문/20261129210116_기술생성시대의 매체미학-기술생성시학_1문항.md`
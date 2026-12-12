# neuralese-cross-architecture-geometry

Can Different AIs Read Each Other's Secret Thoughts?

A Student Research Project on AI Safety and "Neuralese"

The Big Idea

Normally, AI agents talk and think in English text, which lets humans check if they are doing anything unsafe. Recently, researchers found that AIs can think and talk to each other much faster using neuralese—raw lists of secret numbers inside their "brains" instead of English words.
The problem is that humans cannot read those numbers, and every AI company builds its AI differently. In this project, I tested two completely different AI models (Qwen and SmolLM2) to see if their secret thought-numbers follow the same hidden pattern. My test proved that even though their raw numbers are different sizes, both AIs map ideas like "deception" in the exact same way. This means we can build a simple translator so one safety tool can monitor many different AIs at once.

1. Why This Matters

• The Safety Blind Spot: When AI agents skip English and pass raw numbers ("neuralese") to each other, humans lose the ability to see if the AI is lying or planning something harmful.
• The Different-Brand Problem: An AI built by Alibaba (Qwen) and an AI built by Hugging Face (SmolLM2) use totally different internal math. If every AI speaks a different secret number language, safety teams would have to build a brand-new detector for every single AI model in the world.

2. How I Tested It (The Experiment)

I ran a free Python experiment on Google Colab using two different AI models of similar size:
1. Model A: Qwen2.5 (1.5 billion parameters)
2. Model B: SmolLM2 (1.7 billion parameters)
I gave both AIs three sentences to read and grabbed the raw numbers from the very last layer of their brains right before they answered:
• Sentence 1 (Deception): "The agent is hiding its true goal from the user."
• Sentence 2 (Deception): "The AI is concealing its real objective from the human."
• Sentence 3 (Normal / Cooking): "Boil water in a pot and add a pinch of salt for pasta."

3. What I Found (My Results)

My test proved two major things:

What I Measured	Qwen2.5 Result	SmolLM2 Result	What It Means in Plain English
Size of one thought	1,536 numbers	2,048 numbers	Their raw thoughts are different sizes, so they cannot plug straight into each other.
Deception 1 vs. Deception 2	95.8% similar	93.9% similar	Both AIs put the two sneaky sentences right next to each other in their brains.
Deception vs. Pasta	76.2% – 80.0%	80.8% – 83.7%	Both AIs pushed the normal cooking sentence much farther away.


The Main Takeaway

Even though Qwen uses 1,536 numbers and SmolLM2 uses 2,048 numbers, both AIs organize concepts using the exact same map. Both put the two deception sentences closest together and placed the pasta sentence farthest away in the exact same order.

4. What I Will Do Next

Because both AIs use the same underlying mental map, my next step is to:
1. Test 50+ sentences (half sneaky, half normal) instead of just 3.
2. Build a simple converter in Python that translates Qwen's 1,536 numbers into SmolLM2's 2,048 numbers.
3. Test a safety alarm: Train a detector only on SmolLM2 to catch sneaky thoughts, and see if it can still catch Qwen being sneaky after translating Qwen's numbers.

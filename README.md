# EX-02 – CROSS-PLATFORM PROMPTING: EVALUATING DIVERSE TECHNIQUES IN AI-POWERED TEXT SUMMARIZATION
# Date: 05-12-2026
# Reg Number: 212225040132

## 1. AIM

To analyze and compare the performance of various prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought, and Role-Based Prompting) across different AI platforms (ChatGPT, Gemini, Claude AI, and Microsoft Copilot) for summarizing technical articles.

## 2. OBJECTIVE

1. To understand different prompt engineering techniques.
2. To generate summaries using different AI platforms.
3. To compare the accuracy and quality of generated summaries.
4. To identify which prompting technique produces the best summary.
5. To understand how AI simplifies complex technical information for undergraduate students.

## 3. INTRODUCTION

Prompt engineering is the process of giving clear instructions to an AI model to get the desired output.

Different prompting techniques help AI understand user requirements and generate better responses.

In this experiment, four prompting techniques are used:

- Zero-Shot Prompting: Asking AI to perform a task without giving examples.
- Few-Shot Prompting: Giving examples before asking AI to perform a task.
- Chain-of-Thought Prompting: Asking AI to organize information through logical steps.
- Role-Based Prompting: Giving AI a specific role, such as a teacher or technical writer.

These techniques are tested using ChatGPT, Gemini, Claude AI, and Microsoft Copilot.

## 4. TECHNICAL ARTICLE – THE BASICS OF BLOCKCHAIN TECHNOLOGY

**Article:**

Blockchain is a digital technology used to store information securely across multiple computers. It is a distributed digital ledger that records transactions in blocks. Each block contains transaction data, a timestamp, and a cryptographic hash that connects it to the previous block.

Blockchain works through a network of computers called nodes. Instead of depending on a single central authority, the network maintains a shared copy of the ledger. When a new transaction takes place, the network checks whether the transaction is valid using a consensus mechanism.

After verification, the transaction is added to a new block. The block is connected to the previous block using cryptographic hashing. This creates a chain of blocks, which makes unauthorized changes difficult because changing one block affects the links between blocks.

One important feature of blockchain is decentralization. It means that information is not controlled by only one organization. Another feature is transparency, where participants with permission can view recorded transactions. Blockchain also provides security through cryptographic techniques.

There are different types of blockchain networks. Public blockchains allow anyone to participate, while private blockchains restrict access to authorized users. Consortium blockchains are managed by a group of organizations.

Blockchain technology is widely used in cryptocurrency, banking, supply chain management, healthcare, digital identity, and smart contracts. Smart contracts are computer programs that automatically execute agreements when predefined conditions are satisfied.

Although blockchain provides several advantages, it also has limitations. Some blockchain networks consume large amounts of energy, process transactions slowly, and require high storage capacity. Privacy, scalability, and regulatory challenges are also important concerns.

In conclusion, blockchain is an innovative technology that provides secure, transparent, and decentralized data management. It has the potential to improve many industries, but its limitations must be considered before implementation.

## 5. BLOCKCHAIN TECHNOLOGY – WORKING PROCESS

Blockchain is a distributed digital ledger that stores information in connected blocks.

**Working Process:**

1. Transaction: A user starts a digital transaction.
2. Verification: Network computers check the transaction.
3. Block Creation: Verified transactions are grouped into a block.
4. Hashing: A cryptographic hash is generated for the block.
5. Linking: The new block is connected to the previous block.
6. Storage: The updated blockchain is shared across the network.

**Diagram:**

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/9f86e030-f7a7-4ea3-9b03-d2cb9a46e7f5" />


**Main Features:**

- Decentralization
- Transparency
- Security
- Immutability
- Distributed Ledger

## 6. PROMPTING TECHNIQUES AND EXPERIMENTAL OUTPUTS

### EXPERIMENT 1: ZERO-SHOT PROMPTING

**Definition:**

Zero-Shot Prompting means giving a direct instruction to AI without providing any examples.

**Prompt Used:**

"Summarize the article 'The Basics of Blockchain Technology' in 100 words. Use simple English suitable for undergraduate students. Include its meaning, working process, advantages, applications, and limitations."

**Sample Generated Output:**

Blockchain is a digital system that stores information securely in connected blocks. It works through a network of computers instead of a single central authority. Each block contains transaction details and a unique hash. Network members verify transactions before adding them to the blockchain. Its main advantages are security, transparency, and decentralization. Blockchain is used in cryptocurrency, banking, healthcare, and supply chain management. However, it also has limitations such as slow transaction speed, high energy consumption, and storage requirements. Blockchain is an important technology for secure digital transactions.

**Observation:**

The output is short, direct, and easy to understand, but some technical details may be missing.

### EXPERIMENT 2: FEW-SHOT PROMPTING

**Definition:**

Few-Shot Prompting means providing examples to guide the AI in generating the required output.

**Prompt Used:**

Example 1:

Input: Artificial Intelligence allows computers to perform tasks that normally require human intelligence.

Output: AI enables computers to perform intelligent tasks.

Example 2:

Input: Cloud computing provides online storage and computing services through the internet.

Output: Cloud computing provides computing services online.

Now summarize the article "The Basics of Blockchain Technology" in the same simple style. Include its working process, features, applications, and limitations.

**Sample Generated Output:**

Blockchain is a decentralized digital ledger that stores information in connected blocks. Each block contains transaction data and a cryptographic hash. Computers in the network verify transactions using consensus mechanisms. This makes unauthorized changes difficult. Blockchain provides security, transparency, and decentralization. It is used in cryptocurrency, banking, healthcare, supply chains, and smart contracts. Different types include public, private, and consortium blockchains. However, blockchain faces challenges such as scalability, energy consumption, transaction speed, and privacy.

**Observation:**

The output follows the example style and provides a more consistent summary.

### EXPERIMENT 3: CHAIN-OF-THOUGHT PROMPTING

**Definition:**

Chain-of-Thought Prompting asks the AI to organize the task into logical steps before producing the final answer.

**Prompt Used:**

"Analyze the article 'The Basics of Blockchain Technology' and prepare a summary for undergraduate students.

Organize the task into these steps:

1. Identify the main concept.
2. Find the important features.
3. Understand how blockchain works.
4. Identify its applications.
5. Identify its limitations.
6. Write a final summary in simple English.

Provide only the final summary with clear headings."

**Sample Generated Output:**

**Meaning:** Blockchain is a decentralized digital ledger used to store information securely.

**Working:** Transactions are verified by network computers and stored in blocks. Each block is connected to the previous block through cryptographic hashing.

**Features:** Its important features include decentralization, transparency, security, and data integrity.

**Applications:** Blockchain is used in cryptocurrency, banking, healthcare, supply chain management, and smart contracts.

**Limitations:** It may have high energy consumption, slow processing speed, scalability issues, and privacy challenges.

**Final Summary:**

Blockchain is a modern technology that stores data securely in connected blocks. It removes the need for a single central authority and improves transparency and trust. It is useful in many industries, but technical and regulatory challenges still need to be addressed.

**Observation:**

The output is well-organized and covers the important points systematically.

### EXPERIMENT 4: ROLE-BASED PROMPTING

**Definition:**

Role-Based Prompting means assigning a particular role to the AI to generate an answer from that perspective.

**Prompt Used:**

"You are an experienced computer science professor teaching undergraduate students.

Explain and summarize the article 'The Basics of Blockchain Technology' in simple English.

Use easy words and real-world examples. Include the meaning, working, features, applications, advantages, and limitations. Keep the summary around 150 words."

**Sample Generated Output:**

As a computer science professor, I would explain blockchain as a digital record book shared among many computers.

For example, imagine a notebook where many people can view transactions, but nobody can secretly change the previous records.

Blockchain stores information in blocks. Each block is connected to the previous block using cryptographic hashes. Network computers verify transactions before adding them to the chain.

Its main features are security, transparency, and decentralization. Blockchain is useful in cryptocurrency, banking, healthcare, and supply chain management. Smart contracts can automatically perform agreements when certain conditions are met.

However, blockchain also has disadvantages, including high energy usage in some networks, slow processing, and scalability problems.

Therefore, blockchain is a useful technology for secure information sharing and digital transactions.

**Observation:**

The output is more student-friendly because the AI explains the topic like a teacher.

## 7. CROSS-PLATFORM COMPARISON

The following table provides illustrative sample outputs for the four AI platforms.

| Prompting Technique | ChatGPT | Gemini | Claude AI | Microsoft Copilot |
|---|---|---|---|---|
| Zero-Shot | Clear and direct | Concise explanation | Natural language | Short summary |
| Few-Shot | Follows examples | Consistent format | Detailed wording | Structured output |
| Chain-of-Thought | Organized points | Step-based summary | Logical explanation | Sequential summary |
| Role-Based | Teacher-style answer | Student-friendly answer | Detailed teaching style | Practical explanation |

## 8. EVALUATION CRITERIA

The generated summaries are evaluated using the following factors.

| Criteria | Description | Marks |
|---|---|---:|
| Accuracy | Correct technical information | 20 |
| Clarity | Easy to understand | 20 |
| Conciseness | Avoids unnecessary details | 15 |
| Completeness | Covers all important points | 20 |
| Relevance | Focuses on the main topic | 15 |
| Student-Friendly | Suitable for undergraduate students | 10 |
| TOTAL | | 100 |

## 9. SAMPLE EVALUATION TABLE

The following is an illustrative scoring example to demonstrate how the experiment can be evaluated.

| AI Platform | Zero-Shot | Few-Shot | Chain-of-Thought | Role-Based |
|---|---:|---:|---:|---:|
| ChatGPT | 82 | 88 | 94 | 91 |
| Gemini | 84 | 90 | 92 | 89 |
| Claude AI | 86 | 89 | 93 | 92 |
| Microsoft Copilot | 80 | 86 | 89 | 87 |

**Note:** These are hypothetical demonstration scores, not measured benchmark results. Actual scores should be assigned after testing the platforms.

## 10. COMPARISON AND ANALYSIS

Based on the illustrative outputs:

1. Zero-Shot Prompting: Best for quick and simple summaries.
2. Few-Shot Prompting: Best for maintaining a consistent summary format.
3. Chain-of-Thought Prompting: Best for organizing important information logically.
4. Role-Based Prompting: Best for explaining technical concepts in student-friendly language.

**Platform Observations:**

- ChatGPT: Produces clear and structured summaries.
- Gemini: Provides concise explanations and organized content.
- Claude AI: Produces natural and detailed explanations.
- Microsoft Copilot: Provides direct and practical summaries.


## 13. RESULT

The experiment demonstrates how different prompting techniques can be used to summarize the technical article "The Basics of Blockchain Technology" across ChatGPT, Gemini, Claude AI, and Microsoft Copilot.

Zero-Shot prompting provides quick summaries, Few-Shot prompting improves consistency, Chain-of-Thought prompting helps organize information, and Role-Based prompting makes explanations more understandable.

Among the illustrative examples, Chain-of-Thought prompting produces a well-structured summary, while Role-Based prompting provides a student-friendly explanation.


For an online learning platform, combining Chain-of-Thought and Role-Based prompting can help generate clear, accurate, and easy-to-understand educational summaries.

Therefore, prompt engineering plays an important role in improving AI-generated content for undergraduate students.

# 📘 N-gram Language Models

## 🔍 What is an N-gram Model?

An **n-gram model** is a simple language model that predicts the next word based on the **previous (n−1) words**.

👉 It uses patterns from text to guess what comes next.

---

## 🧠 Meaning of “n-gram”

- **Unigram (n = 1):** "I"  
- **Bigram (n = 2):** "I am"  
- **Trigram (n = 3):** "I am happy"  

---

## ⚙️ How it works

It uses **probability based on frequency**.

### Example:
- "I am" → common  
- "I apple" → rare  

👉 So the model predicts:
> After "I" → "am" is more likely

---

## 🎯 Purpose

- Predict the next word  
- Calculate how likely a sentence is  
- Learn basic language patterns  

---

## 📊 Uses

- Autocomplete (early keyboards)  
- Spell checking  
- Speech recognition (older systems)  
- Machine translation (before deep learning)  

---

## ⚠️ Limitations

- ❌ Only looks at **short context**  
- ❌ Cannot understand meaning  
- ❌ Needs a lot of data  
- ❌ Memory increases when n gets bigger  

---

## 📉 Data Sparsity Problem

As n increases:
- Possible word combinations increase a lot  
- Many combinations never appear in data  

👉 This leads to missing or zero probabilities

---

## ❓ Are N-gram Models Still Useful?

### ✅ Yes (but limited use)
- Simple systems  
- Learning/basic understanding  
- Low-resource environments  

### ❌ Mostly replaced by:
- Neural networks (RNNs, Transformers, LLMs)

---

## ⚖️ N-gram vs Neural Models

| Feature | N-gram | Neural Models |
|--------|--------|--------------|
| Context | Short | Long |
| Learning | Counts words | Learns patterns |
| Understanding | No meaning | Understands context |
| Flexibility | Low | High |

---

## 🧩 Final Takeaway

> N-gram models are simple and fast, but they cannot understand long context or meaning, which is why modern AI uses neural language models.

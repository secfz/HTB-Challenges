1 file changed
+221
-0
like-a-glove-writeup.md
# Hack The Box — Like a Glove

**Category:** Misc  
**Difficulty:** Easy  
**Model:** `glove-twitter-25`

## Challenge Description

The challenge gives a list of strange analogies such as:

```text
Like non-mainstream is to efl, battery-powered is to?
```

The words are not meant to be interpreted normally. They are vectors in a word-embedding model. The task is to use the relationship between the first three words to predict the fourth word, then concatenate the predicted words into the flag.

The challenge also notes that the final flag must be ASCII and start with `htb{`.

## Extracting the Challenge File

The archive was password protected, so I extracted it with:

```bash
unzip -P hackthebox -o a12c739d-*.zip -d like_a_glove
```

The archive contained:

```text
chal.txt
```

I inspected the file:

```bash
cat like_a_glove/chal.txt
```

Every line follows this format:

```text
Like A is to B, C is to?
```

This is the standard word analogy format:

```text
A : B :: C : ?
```

## Understanding the Embedding Calculation

Word embeddings represent words as vectors. The relationship between two words can be represented as a vector difference.

For each line, the missing word is calculated using:

```text
result = vector(B) - vector(A) + vector(C)
```

The model word whose vector is closest to `result` is selected as the answer.

For example, the first line becomes:

```text
vector("efl") - vector("non-mainstream") + vector("battery-powered")
```

The closest word to that resulting vector is one character or string fragment belonging to the final flag.

## Downloading the GloVe Model

The model used by the challenge is `glove-twitter-25`. It can be downloaded through the Gensim model repository:

```bash
curl -L -o /tmp/glove-twitter-25.gz \
  https://github.com/RaRe-Technologies/gensim-data/releases/download/glove-twitter-25/glove-twitter-25.gz
```

The model file uses this format:

```text
word value1 value2 value3 ... value25
```

The first line contains the vocabulary size and vector dimension:

```text
1193514 25
```

## Solving the Analogies

I parsed every line with a regular expression, loaded the vectors, calculated the analogy vector, and selected the closest model word using cosine similarity.

The important part of the calculation is:

```python
target_vector = vector_c + vector_b - vector_a
similarities = vectors @ target_vector
```

The vectors are normalized before calculating the similarity so that the result is equivalent to cosine similarity.

## Solver Script

```python
#!/usr/bin/env python3

import gzip
import re
import unicodedata

import numpy as np


MODEL = "/tmp/glove-twitter-25.gz"
CHALLENGE = "chal.txt"


with open(CHALLENGE, "r", encoding="utf-8") as handle:
    lines = handle.read().splitlines()

needed_words = set()
for line in lines:
    match = re.match(r"Like (.+?) is to (.+?), (.+?) is to\\?", line)
    if match:
        needed_words.update(match.groups())


vectors_by_word = {}
all_words = []
all_vectors = []

with gzip.open(MODEL, "rt", encoding="utf-8") as handle:
    next(handle)  # Skip the vocabulary-size header

    for line in handle:
        parts = line.rstrip().split(" ")
        word = parts[0]
        vector = np.array(parts[1:], dtype=float)

        if word in needed_words:
            vectors_by_word[word] = vector

        all_words.append(word)
        all_vectors.append(vector)

all_vectors = np.vstack(all_vectors)
vector_norms = np.linalg.norm(all_vectors, axis=1)

result = ""

for line in lines:
    match = re.match(r"Like (.+?) is to (.+?), (.+?) is to\\?", line)
    if not match:
        continue

    word_a, word_b, word_c = match.groups()

    if not all(word in vectors_by_word for word in (word_a, word_b, word_c)):
        continue

    target = (
        vectors_by_word[word_b]
        - vectors_by_word[word_a]
        + vectors_by_word[word_c]
    )

    similarities = all_vectors @ target
    similarities /= vector_norms * np.linalg.norm(target)

    closest_index = int(np.argmax(similarities))
    closest_word = all_words[closest_index]
    result += closest_word

    print(f"{word_c} -> {closest_word}")

print("Raw result:", result)
print("Normalized:", unicodedata.normalize("NFKC", result))
```

I ran it with:

```bash
python3 solve.py
```

## Unicode Normalization

The raw output contained full-width Unicode digits such as:

```text
０ １ ２ ３ ４ ５ ７
```

These are visually similar to normal ASCII digits but are different Unicode characters. For example:

```text
０ = U+FF10
0 = U+0030
```

I normalized the result with Unicode NFKC normalization:

```python
unicodedata.normalize("NFKC", result)
```

The normalized output was:

```text
htb{h4rm0n1ou5_hymn_0f_h1ghd1m3ns10n4l_subl1me_5ymph0ny_0f_num3r1cal_nuanc3_1n_tr3mend0u5_t4p3stry_0f_t3xtu4l_7r4n5f0rma7ion}
```

## Flag

```text
htb{h4rm0n1ou5_hymn_0f_h1ghd1m3ns10n4l_subl1me_5ymph0ny_0f_num3r1cal_nuanc3_1n_tr3mend0u5_t4p3stry_0f_t3xtu4l_7r4n5f0rma7ion}
```


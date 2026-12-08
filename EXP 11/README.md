# Exp 11 - Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
Read the input string from the user and calculate the frequency of occurrence of each unique character.

### Step2:
Create leaf nodes for each character containing the character and its frequency, and store them in a list sorted in ascending order of frequency.

### Step3:
Extract the two nodes with the smallest frequencies and combine them into a new internal parent node whose frequency equals the sum of the two child frequencies.

### Step4:
Repeat Step 3 until only one root node remains, forming the complete Huffman Tree.

### Step5:
Traverse the Huffman Tree from the root to each leaf node—assigning '0' for every left branch and '1' for every right branch—and print each character along with its generated Huffman code.

 
## Program:

```

import heapq
from collections import Counter

class Node:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    def __lt__(self, other):
        return self.freq < other.freq


def huffman_coding(text):
    freq = Counter(text)

    heap = []

    for char, count in freq.items():
        heapq.heappush(heap, Node(char, count))

    while len(heap) > 1:
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        parent = Node(None, left.freq + right.freq)
        parent.left = left
        parent.right = right

        heapq.heappush(heap, parent)

    root = heap[0]

    def generate_codes(node, code):
        if node is None:
            return

        if node.char is not None:
            print(repr(node.char), ":", code if code else "0")
            return

        generate_codes(node.left, code + "0")
        generate_codes(node.right, code + "1")

    print("\nHuffman Codes:")
    generate_codes(root, "")


text = input("Enter the input string: ")

huffman_coding(text)

```

## Output:

<img width="307" height="140" alt="image" src="https://github.com/user-attachments/assets/5a4cb710-9f0d-413a-8e88-e8b75f4bc2c3" />


## Result
Thus the huffman coding was implemented to compress the data using python programming.

# K-Nearest Neighbors (KNN) Workshop

A hands-on, AI-assisted introduction to the K-Nearest Neighbors algorithm. You work in Google Colab, so you do not need to install anything.

## Open the notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/knn-workshop/blob/main/knn_student.ipynb)

1. Click the badge above. You need a Google account.
2. In Colab, click File > Save a copy in Drive. Your work then saves to your own Drive.
3. Run the cells from top to bottom with Shift + Enter.
4. Open Gemini with the spark icon in the bottom toolbar, and turn on Learn Mode.

## What you will do

| Part | Topic | Time |
|---|---|---|
| 1 | The KNN idea in one picture | 5 min |
| 2 | Load and explore the Iris dataset | 10 min |
| 3 | Build KNN from scratch (distance and vote) | 15 min |
| 4 | The same model with scikit-learn | 10 min |
| 5 | Choose K and see the decision boundary | 10 min |
| 6 | Why feature scaling matters (Wine dataset) | 5 min |
| 7 | Challenge: the curse of dimensionality | 5 min |

All datasets ship with scikit-learn. The notebook downloads no files.

## Files

| File | Purpose |
|---|---|
| `knn_student.ipynb` | The workshop notebook. Cells marked `# TODO` are for you to complete. |
| `knn_solution.ipynb` | The complete notebook, with no outputs. |
| `knn_solution_with_outputs.ipynb` | The complete notebook, with all outputs and plots saved. Use it to review. If Colab is slow, use it as a backup. |

## How to use AI in this session

Gemini is your tutor, not your answer key. Use it to get hints, explanations, and code reviews. The notebook has "Ask Gemini" prompts at good points to try.

One rule: when the AI tells you something, test it with code.

## For the instructor

Before the session:

1. Replace `YOUR_USERNAME` in the badge link with your GitHub username.
2. Run `knn_solution.ipynb` in Colab once, from top to bottom, to make sure that it works.
3. Open `knn_student.ipynb` in Colab and add the Custom Instructions below for Gemini. Custom Instructions save with the notebook, so every student copy gets them.
4. Put a short link or QR code to this repo on your first slide.
5. Share `knn_solution.ipynb` after the session.

Suggested Custom Instructions for Gemini:

```
This notebook is a beginner workshop on the K-Nearest Neighbors algorithm.
The students are university engineering students who know basic Python.
When a student asks about a TODO cell, give a hint or ask a guiding question.
Do not write the complete solution for a TODO cell.
Explain concepts in plain language, with small numeric examples.
When a student makes a claim about KNN, suggest a short code experiment to test it.
```

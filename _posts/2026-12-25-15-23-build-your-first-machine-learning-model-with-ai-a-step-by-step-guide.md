---
layout: post
title: "Build Your First Machine Learning Model with AI A Step by Step Guide"
subtitle: "How to Create a Trustworthy ML Pipeline with Zero Coding and Human Oversight"
cover-img: /assets/img/crag_chatbot_local_spc_agent_cover1.png
thumbnail-img: /assets/img/machine_learning_model_creation_with_ai.png
share-img: /assets/img/machine_learning_model_creation_with_ai.png
tags: [machine learning, AI, data science, no code, regression, model validation, Colab, data preparation, random forest, linear regression]  
author: Kayhan Kaptan - Medical Physics, Quality Control, Data Science and Automation
---

[![](/assets/img/machine_learning_model_creation_with_ai.png)](https://www.youtube.com/channel/UCWkX7E-ImVbf0O3ocAW51wg)

Have you ever wondered if you can build a machine learning model without writing a single line of code? With modern AI assistants, the answer is yes — but creating code that runs is not the same as creating a model you can trust. In this guide, you will learn how to build your first machine learning model with the help of an AI agent, step by step. More importantly, you will discover how to verify the model's performance so you can rely on its predictions.

## What is Machine Learning and Why Does It Matter?

Traditional programming requires a human to write explicit rules. For example, in pharmaceutical research, scientists once used Lipinski's Rule of Five to decide if a molecule behaves like a drug — a simple yes or no based on fixed thresholds.

Machine learning flips this approach. Instead of a person writing the rule, the computer learns the rule from data. Linear regression, for instance, fits a line through data points to minimize prediction errors. The fitted line becomes your model. Now, rather than writing rules to identify drug-like molecules, you can train a model to predict something continuous, like water solubility, directly from measured examples.

An AI agent can help build this model — a process known as agentic machine learning. You define a goal, such as predicting solubility from molecular properties, and grant the agent access to your data and tools. The agent plans the steps, writes code, executes it, and waits for results. If it detects duplicate rows, it can revise the code and rerun. As the human supervisor, you decide what constitutes a fair evaluation.

## The Danger of Letting AI Run Unchecked

What happens if you give the agent a single command to build the entire pipeline? In a test with six runs (three with one model and three with another), all six used a baseline and a test set. Random forest scored an R² between 0.87 and 0.89 — close to 1, which looks excellent.

But four critical things were missing:

1. None showed training scores alongside test scores, so you could not detect if the model was merely memorizing data (overfitting).
2. None inspected the data beforehand for issues like duplicate rows.
3. At least two runs used the test set to choose the final model, which is like cheating by looking at exam answers.
4. You received a script and a summary but no step-by-step workflow you could follow.

This is why you must understand the work well enough to trust it. With "vibe coding," a great score can hide serious problems. For example, if you split data before cleaning, a training row and a test row might be nearly identical — the model has already seen the answer, inflating its reported performance.

The solution is to keep a human in the loop. In agentic machine learning, the agent proposes a solution, but you define the rules, check the evidence, and decide what to change.

## The Tools You Will Use

To verify the agent's work, you need the right tools:

- **Gemini (Google's AI)** writes the code.
- **Colab (Google's notebook environment)** runs the code.
- **Pandas** loads data and counts repeated rows.
- **Scikit-learn** trains and tests the models.

We will use ten targeted prompts so you can inspect each step. Let's walk through the entire process.

## Step-by-Step: Building and Verifying Your First ML Model

### Step 1: Set Up Your Workspace

First, you need a Google account to use Colab. The dataset contains 1,144 measurements of molecular properties and their measured water solubility (log S). If you use another AI coding assistant, start your first prompt with "Let's work in a notebook" — this ensures you get a step-by-step workflow instead of a confusing script.

Open a blank Colab notebook and keep ten prompts handy. I will show you the full sequence so you can check your results against the completed notebook.

### Step 2: Frame the Problem

Imagine you have a new molecule. How much of it would dissolve in water? Could you estimate this before running a lab experiment? Solubility is measured on a log S scale. Each step on this scale means ten times more substance dissolves. For example, -2 means ten times more soluble than -3.

You do not need chemistry knowledge to follow. The CSV file contains four molecular descriptors (properties) for each molecule: LogP (octanol-water partition coefficient), molecular weight, number of rotatable bonds, and aromatic proportion. These numbers describe the molecule to a computer. The target is the measured log S value.

### Step 3: Inspect and Clean the Data

**Prompt 1: Check the data.**

Ask the AI to load the data and inspect it before building anything. Verify that the code only inspects — no training yet. You should see 1,144 rows and 5 columns with no missing values. You will also find 15 exact duplicate rows. Some rows differ only by tiny rounding errors. Clean these before splitting the data.

The `describe()` table gives a quick summary. Log S ranges from about -11.6 to positive values. The inputs (descriptors) are all numeric, so this is a regression problem.

### Step 4: Split the Data Fairly

**Prompt 2: Round to 12 decimals, remove duplicates, then reserve 20% for testing with a random seed of 100.**

Before the model learns anything, set aside some molecules. This is like keeping exam questions separate from the practice set. The training set is for practice; the test set remains hidden until the end.

Three things to verify:
1. The split is train-test (not train-validation-test yet).
2. The test size is 20% (225 rows) and training is 80% (899 rows).
3. A fixed random state (seed) ensures the split is reproducible.

We removed the 15 exact duplicates plus 5 near-duplicates (after rounding to 12 decimals), leaving 1,124 rows. The random seed is critical — without it, the split changes every time you run the notebook, and every score changes with it.

### Step 5: Build a Baseline Model

**Prompt 3: Build a linear regression baseline. Compare training and validation scores.**

Our baseline is the model to beat. Split the training data again: 719 rows for fitting, 180 for validation. The test set remains locked away. A large gap between training and validation scores can signal overfitting.

Linear regression fits a straight line using all four inputs. The mean squared error (MSE) averages the squared prediction errors (lower is better). R² tells what fraction of variance the model explains. On validation data, the R² is 0.78 — the model explains about 78% of the variation in log S.

### Step 6: Try a More Powerful Model

**Prompt 4: Try a random forest and compare it to the baseline. What do its parameters do? How do scores change if you make trees shallower or deeper?**

A decision tree asks a few yes/no questions about a molecule and arrives at an estimate. A random forest averages many such trees, each trained on a different random sample of molecules. Three key parameters:
- Number of trees (default 100)
- Maximum depth (how deep each tree can grow)
- Random seed (for reproducibility)

At depth 2, both training and validation scores are 0.76 — slightly worse than linear regression. At depth 3, validation improves to 0.82. At depth 5, it's about 0.85, then plateaus. Meanwhile, training score climbs to 0.98. This widening gap is a red flag for overfitting.

Using 10 trees gives about 0.85 R²; 100 trees give 0.86. Doubling to 200 changes almost nothing.

### Step 7: Compare Models Fairly with Cross-Validation

**Prompt 5: Compare fairly. How do you choose a winner without cheating? Use cross-validation.**

With random splits, a row might end up in validation multiple times. In 5-fold cross-validation, each row gets its turn exactly once. You split training data into five equal parts. Build a model on four parts, apply it to the fifth (unseen) part, and record the score. Rotate and repeat. Average the five scores. The test set is never used for choosing.

**Prompt 6: Which model is actually best? Compare them fairly without using the test set to choose.**

Run 5-fold cross-validation only on training data. The default random forest (depth unspecified, 100 trees) averages about 0.86 R². Linear regression scores 0.75. Shallow random forest (depth 2) scores 0.73. Default random forest wins.

Now unlock the test set. The R² is about 0.9. Test rows did not influence the choice of winner.

### Step 8: Understand What the Model Learned

**Prompt 6 (cont): Which features matter most? What does this tell us about solubility? Show it in a chart and explain simply.**

The AI plots feature importance from the random forest next to coefficients from the linear model. Feature importance alone cannot establish cause and effect. But the molecule's LogP accounts for 82% of the forest's feature importance. Molecular weight comes next at about 13%. In the linear model, the LogP coefficient is negative, meaning oilier molecules are less soluble — which makes chemical sense.

**Prompt 7: Show me predicted vs actual solubility on the test set and tell me where the model is worst.**

The AI plots predicted vs actual values using the test set. Points near the diagonal line are good predictions. Look at the first big miss: the measured value is about 0.7 positive, but the model predicts -2.3. At the other extreme, the actual value is -11.6 but the prediction is -8.6. We have very few examples at these extremes — remember, one step on log S means ten times more. We missed our target by about three steps, meaning the measured solubility was about 8,000 times larger than predicted.

### Step 9: Save and Reuse the Model

**Prompt 8: How do I use it on a new molecule? Save it so I can reuse it.**

Training only happens once. After that, you give the model four numbers for a molecule and it returns a log S value. The model is saved to a file. Reload it, input the four descriptors for molecule one, and get a log S value. Then do the same for additional molecules.

A caution: the saved model was retrained on all data including the test set. This is normal for deployment, but the test score you reported belongs to the model before retraining, not this new version.

Try ethylvanillin with fresh inputs. Your saved model just predicted a log S of -2.17. You have made your first prediction on a new molecule.

### Step 10: Audit Your Work

**Prompt 9: Read this notebook and tell me what might be incorrect or misleading about how the model was built and evaluated. What would you change?**

Before asking the AI, try to explain it yourself. Why did we keep those 225 rows hidden? The test line stayed hidden so we could judge the winner fairly.

**Prompt 10: Explain this notebook to me as if I were a beginner in machine learning.**

The AI details every step from loading data to saving the model. Your answers should match: the test set remained hidden until the final evaluation.

## Summary of the 10 Prompts

1. Check the data
2. Round and split
3. Build linear regression baseline
4. Try random forest with depth experiments
5. Compare with cross-validation
6. Choose winner and evaluate on test
7. Visualize predictions and errors
8. Save and reuse the model
9. Audit for mistakes
10. Explain the workflow in simple terms

You have built your first machine learning model with AI. Now here is a challenge: try gradient boosting on the same data and see if it beats random forest on cross-validation.

The best way to learn is to practice. Go ahead and run these prompts yourself. Enjoy the journey.

---

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kaptan Data Solutions</title>
    <style>
        .citation {
            background-color: #f3e8ff;
            border-left: 4px solid #8b5cf6;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
        }
        .citation h3 {
            color: #6b21a8;
            margin-top: 0;
        }
        .citation a {
            color: #7c3aed;
            text-decoration: none;
        }
        .citation a:hover {
            text-decoration: underline;
        }
        .expertise-list {
            margin: 15px 0;
        }
        .hashtags {
            font-weight: bold;
            color: #7c3aed;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <div class="citation">
        <h3>🔍 Discover Kaptan Data Solutions — your partner for medical-physics data science & QA!</h3>

    <p>We're a French startup dedicated to building innovative web applications for <strong>medical physics, and quality assurance (QA)</strong>.</p>

    <p>Our mission: provide hospitals, cancer centers and dosimetry labs with powerful, intuitive and compliant tools that streamline beam-data acquisition, analysis and reporting.</p>

    <p>
      <a href="https://kaptandatasolutions.github.io/">🌐 Explore all our medical-physics services and tech updates</a><br>
      <a href="https://kaptan-data-solutions.app/">💻 Test our ready-to-use QA dashboards online</a>
    </p>

    <p><strong>Our expertise covers:</strong></p>
    <div class="expertise-list">
      📊 Interactive dashboards for linac performance & trend analysis<br>
      🔬 Patient-specific dosimetry and image QA (EPID, portal dosimetry)<br>
      📈 Statistical Process Control (SPC) & anomaly detection for beam data<br>
      🤖 Automated QA workflows with n8n + AI agents (predictive maintenance)<br>
      📑 DICOM-RT / HL7 compliant reporting and audit trails
    </div>

    <p>Leveraging advanced Python analytics and n8n orchestration, we help physicists automate routine QA, detect drifts early and generate regulatory-ready PDFs in one click.</p>

    <p>Ready to boost treatment quality and uptime? Let's discuss your linac challenges and design a tailor-made solution!</p>

    <div class="hashtags">
      #MedicalPhysics #Radiotherapy #LinacQA #DICOM #DataScience #Automation
    </div>

    <p><a href="https://kaptandatasolutions.github.io/submit-project/">Request a quote</a></p>
        
        <p>Get in touch to discuss your specific requirements and discover how our tailor-made solutions can help you unlock the value of your data, make informed decisions, and boost operational performance!</p>
        
        <div class="hashtags">
            #DataScience #Automation #Python #n8n #Streamlit #DataAnalysis #AI #Visualization
        </div>
        
        <p><a href="https://www.kaptan-data-solutions.app/contact/">Submit your project brief and receive a proposal</a></p>
    </div>
</body>
</html>